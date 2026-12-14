# DSH 控制与网页转发（dsh-fetch-page）

一套让 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 具备「浏览器登录态抓取」能力的工具链，由三部分组成：

- **Chrome 扩展**（`extension/`）：控制 DSH web 服务的启动/重启/停止，定时检查 DSH 新版本、一键更新并重新构建，并作为「带 Cookie 的 HTTP 转发」的浏览器端执行者。
- **转发守护进程**（`daemon/`）：常驻本地 HTTP 服务，既是转发中转，也负责 DSH 进程的生命周期控制与版本检查/更新（status / start / stop / restart / version / update-check / update）。
- **DSH 常驻插件**（`dsh-plugin/`）：为 Agent 提供 `fetch_page` 工具，把 HTTP 请求交给守护进程、经浏览器用当前登录 Cookie 抓取页面并绕过 CORS。

控制与转发统一走守护进程的 HTTP 接口。原生消息宿主（native messaging host，`com.dsh.control`）仅作「启动兜底」：扩展 service worker 加载时唤起一次宿主，由宿主确保守护进程在运行；宿主未安装时静默降级，不影响正常功能。

## 架构

```
                    ┌─────────────── 控制(status/start/stop/restart) ───────────────┐
                    ▼                                                               │
DSH fetch_page 工具 ──POST /forward──▶ 守护进程 127.0.0.1:9317 ──长轮询 /pending──▶ 扩展 background ──fetch(带 Cookie)──▶ 目标站点
                                          ▲                                             │
                                          └────────────────── POST /result ──────────────┘
```

- 守护进程独立于 DSH 常驻运行（launchd 保活），DSH 重启后转发链路不丢。
- 扩展后台持续长轮询守护进程，并通过 `fetch` 调守护进程的控制端点。
- 扩展加载时经 native messaging 唤起一次宿主，确保守护进程在运行（launchd 未装或守护进程意外退出时可自愈）；宿主未安装则静默降级。

## 安装

### 1. 加载 Chrome 扩展

1. 打开 `chrome://extensions`，开启右上角「开发者模式」。
2. 点「加载已解压的扩展程序」，选择本仓库的 `extension/` 目录。
3. 记住扩展 ID（或保持 `manifest.json` 里的 `key` 不变，扩展 ID 固定为 `gmhbeifoddcbdnajnhhghdfojmhlojgb`）。

> 扩展声明了 `nativeMessaging` 权限，用于启动时经宿主 `com.dsh.control` 确保守护进程在运行。宿主未安装时静默降级，仅失去「启动自愈」兜底，不影响控制与转发。

### 2. 启动守护进程（launchd 常驻）

编辑 `daemon/com.dsh.relay.plist`，把程序参数里的守护进程路径改成你机器上的绝对路径：

```xml
<string>/绝对/路径/daemon/dsh-relay-daemon</string>
```

然后安装并加载（macOS）：

```bash
chmod +x daemon/dsh-relay-daemon
cp daemon/com.dsh.relay.plist "$HOME/Library/LaunchAgents/com.dsh.relay.plist"
launchctl unload "$HOME/Library/LaunchAgents/com.dsh.relay.plist" 2>/dev/null || true
launchctl load -w "$HOME/Library/LaunchAgents/com.dsh.relay.plist"
```

验证：

```bash
curl http://127.0.0.1:9317/status
# => {"ok":true,"running":false,"pid":null}   （DSH 未启动时）
```

守护进程相关环境变量（可选，设置给 launchd 或手动启动时）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DSH_CHECKOUT` | `~/deepseek-harness` | DSH checkout 目录 |
| `DSH_PORT` | `3080` | DSH web 端口 |
| `DSH_DAEMON_PORT` | `9317` | 守护进程监听端口 |
| `DSH_START_CMD` | `node apps/cli/lib/bin.js web --port 3080` | DSH 启动命令（整条覆盖） |
| `DSH_REMOTE` | `origin` | 版本检查/更新使用的 git remote 名 |
| `DSH_REPO_URL` | `https://github.com/deepseek-ai/deepseek-harness` | 版本对比链接使用的仓库地址 |

> 开发模式用户可把 `DSH_START_CMD` 设为
> `node --import tsx/esm apps/cli/src/bin.ts web --port 3080`。

### 3. 安装 DSH 常驻插件

`dsh-plugin/` 是一个标准的 DSH workspace 插件包（`@deepseek-ai/dsh-tool-fetch-page`）。

1. 把 `dsh-plugin/` 放进 DSH checkout 的 `packages/web/tool-fetch-page/`（或作为依赖接入）。
2. 重新安装链接并构建：

```bash
cd /path/to/deepseek-harness
pnpm install
./node_modules/.bin/tsc -b packages/web/tool-fetch-page/tsconfig.json
```

3. 接入组合：把该包加进一个 Agent preset 的工具行（例如复制 `standard` 为 `standard-fetch`，追加）：

```yaml
- id: tool-fetch-page
  name: '@deepseek-ai/dsh-tool-fetch-page'
  config:
    daemonUrl: http://127.0.0.1:9317
    daemonPath: /你的/绝对路径/daemon/dsh-relay-daemon
    workspaceRoot: /你的/工作目录
```

4. 把该 preset 设为默认（`~/.dsh/profiles/web/cordis.patch.yml`）：

```yaml
- id: agent-presets
  config:
    default: standard-fetch
```

5. 重启 DSH。

## 使用方式

### 控制 DSH 服务

点击浏览器工具栏的「DSH 控制」图标：

- **左键**：DSH 未启动则自动启动，然后定位/打开 `http://127.0.0.1:3080`（已有该页面标签则直接激活聚焦，不重复开新标签）。
- **右键**：菜单提供「重启 DSH / 停止 DSH」。

控制请求由后台 service worker 直接 `fetch` 守护进程的 `/status`、`/start`、`/stop`、`/restart` 端点完成。

### 版本检查与一键更新

扩展会定时（默认每 6 小时）调用守护进程的 `/update-check`，对比本地 DSH checkout 与远端分支：

- **当前版本**：右键菜单第一项固定显示，格式为 `package.json 版本 (git commit)`。
- **新版本提示**：发现远端有更新时，系统通知会显示当前版本 → 最新版本，并提供「下载并重建」按钮；扩展图标角标显示「新」，右键菜单中的「下载并重建 DSH」变为可点击。
- **一键更新**：点击后守护进程会依次执行：停止 DSH → 暂存本地已跟踪修改 → `git merge --ff-only` 拉取远端 → 恢复本地修改 → 安装依赖 → 重新构建 → 按需重启 DSH。
- **本地内容保护**：未跟踪的本地插件、`~/.dsh` 下的 profile/设置不会被改动；已跟踪的本地修改会先 `git stash`，拉取完成后自动 `stash pop` 恢复。若恢复时出现冲突，会保留在工作区、停止自动构建并提示手动处理，不会静默覆盖。
- 手动检查/更新可通过右键菜单「检查 DSH 更新」「下载并重建 DSH」触发；更新进度由扩展后台轮询 `/update-status`，完成后发送通知。

### 抓取登录态页面

在 DSH 会话里直接调用 `fetch_page` 工具：

```
fetch_page url=https://example.com/private/page
```

可选参数：

- `method`：HTTP 方法（GET/POST/PUT/DELETE/PATCH，默认 GET）
- `headers`：额外请求头（扩展自动附带浏览器 Cookie）
- `body`：请求体（字符串）
- `mode`：`auto`（默认）/ `fetch` / `render`
  - `fetch`：纯 HTTP 转发，不执行 JS
  - `render`：扩展打开真实标签页执行 JS，等 SPA 渲染稳定后用 Readability + Turndown 提取正文
  - `auto`：先 `fetch`，发现是 SPA 空壳（去脚本后正文 < 300 字符）自动升级为 `render`
- `wait_for_selector`：渲染模式下等待该 CSS 选择器出现后再提取（如 `.content`、`#root table`）
- `target_selector`：只提取该 CSS 选择器对应区域
- `timeout`：渲染等待/请求超时秒数（默认 45，最大 120）
- `scroll`：提取前滚动到底部的次数（无限滚动/懒加载页面，默认 0，最大 20）
- `format`：渲染输出格式 `markdown`（默认）/ `text` / `html`

示例（SPA 渲染抓取）：

```
fetch_page url=https://app.example.com/dashboard mode=render wait_for_selector=.dashboard-cards timeout=30
```

返回：HTTP 状态码、响应头、正文；渲染模式返回 Markdown 正文并附带 `title/text/url/rendered` 字段。

### 解决禅道 Bug（zentao_resolve_bug）

`dsh-plugin` 还提供 `zentao_resolve_bug` 工具：通过浏览器扩展桥接读取禅道
（`zen.sgrl.io`）当前登录态的 Bug 详情与解决表单，解析 `uid`/默认值/必填项，
再提交解决。整个链路复用 `fetch_page` 的浏览器插件桥接，**无需读取 Chrome Cookie 权限**。

```
zentao_resolve_bug bugID=1234 \\
  dryRun=true                  # 只解析并返回提交字段，不真正提交
```

常用参数：

- `bugID`：必填，禅道 Bug ID
- `resolution`：解决方案，默认 `fixed`（`bydesign`/`duplicate`/`external`/`fixed`/`notrepro`/`postponed`/`willnotfix`）
- `reason`：Bug 产生原因，默认 `codeBug`
- `build`：解决版本 build ID 或显示名称；会自动从解决表单的 `resolvedBuild` 下拉里查找匹配的 option value（ID），如 `xx.` → `6780`。缺省自动取该 Bug 最近一次解决版本并做同样的 ID 映射，其次取解决表单默认 `resolvedBuild`
- `comment` / `detail` / `impact`：备注 / bug 详细原因 / 代码变更影响范围
- `assignedTo` / `inChargedBy`：指派给 / Bug 所属人（`inChargedBy` 在该实例为必填，建议显式指定）
- `force`：当前已是「已解决」时仍强制再次解决
- `dryRun`：只解析并返回提交字段，不真正提交

字段约束（提交前本地校验，不满足直接不提交）：

| 字段 | 约束 | 来源 |
| --- | --- | --- |
| `代码变更影响范围`（`impact`） | 不能为空 | 服务端回 `alert('『代码变更影响范围』不能为空。')` |
| `bug详细原因`（`detail`） | ≤ 512 字（按码点计，与 PHP `mb_strlen` 对齐） | 服务端回 `alert('『bug详细原因』长度应当不超过『512』，且大于『0』。')` |

禅道这类校验失败时**仍返回 HTTP 200**，只在响应体里塞一段 `alert('…')` 且 Bug 状态不变；
工具会把这段 alert 原文回显为 `服务端拒绝：…`，并附响应片段，不再只报「状态校验异常」。
`dryRun=true` 时同样会返回 `problems`，可先干跑确认文案是否合规。

### 验证开发结果

`browser-plugin` 提供 `verify_page` 工具：打开真实 Chrome 页面，按 JSON 断言契约校验
DOM/样式/文本，收集 console/network 错误，失败时自动截图留证（浏览器登录态保留）：

```
verify_page url=http://localhost:3000/orders \
  wait_for_selector=.order-list \
  assertions=[{"type":"selector_visible","selector":".btn-primary","expect":true},{"type":"text_contains","selector":".title","text":"订单"},{"type":"count","selector":".order-item","min":1}]
```

断言 `type` 支持：`selector_exists` / `selector_visible` / `text_contains` / `text_equals` /
`count` / `attribute` / `style`。可选 `screenshot=true` 始终截图、`fail_on_console_errors=true`
让 console error 也判定失败。

### 驱动已登录 Chrome（`chrome_*` 工具，推荐）

`browser-plugin` 还内置了一个 **CDP 中枢**：插件进程内持有唯一一条到用户主 Chrome 的连接，
所以「要允许远程调试吗」这个弹窗**每个 Chrome 会话只出现一次**（Chrome 的授权粒度是
一条 WebSocket 一次，任何脚本自己直连都会每次弹一次）。

| 工具 | 参数 | 作用 |
| --- | --- | --- |
| `chrome_hub` | `action: status \| start \| stop` | 起停与健康检查；`connects` 是累计授权次数（应恒为 1） |
| `chrome_cookies` | `domains?`, `includeValues?`, `limit?` | 取主 Chrome cookie；默认只给元信息，不把 value 送进上下文 |
| `chrome_page` | `url`, `expr?`, `waitForSelector?`, `capture?`, `screenshotPath?`, `keep?` | 开页 → 等 → 求值 → 截图；`capture` 抓响应体（等价旧 `probe.js --capture`） |
| `chrome_cdp` | `method`, `params?`, `targetId?`/`sessionId?` | 任意 CDP 方法兜底；给 `targetId` 会自动 attach |

要点：

- **不依赖 browser-harness、不依赖任何 /tmp 脚本**，装上插件就可用；Chrome 用户数据目录按平台自动识别（mac / win / linux），也可用配置 `profileDir` 或环境变量 `CDP_PROFILE_DIR` 覆盖，或用 `cdpWsUrl` 直接指定端点。
- 插件同时在 `127.0.0.1:9334` 开 HTTP 侧车：`/health` `/cookies` `/targets` `/cdp` `/attach` `/events`（SSE）。**bash 里的脚本**直接打这个端口就能复用同一条连接。
- 端口被占用时会先探 `/health`：是**别的进程**的同类 hub 就复用（`external: true`），不是则报可操作的错误。
  `/health` 里带 `pid`，本进程自己的侧车不会被误当成外部 hub（否则上游死了也不会重建）。
- 插件卸载 / 宿主退出时自动关连接、关端口（挂在 `ctx.effect` 上）。
- 没装插件的机器可以用同一个实现起 CLI：`node resources/cdp-hub.mjs`（零外部依赖，仅需 Node ≥ 18）。
- 旧的 `browser` / `verify_page` 仍保留（走 browser-harness CLI），但只作为没有 hub 时的兜底。

#### 断线重连与 `/health`

Chrome 的远程调试授权是**每条 WebSocket 一次**，所以「断线就每 1.5s 重连一次」会变成
「每 1.5s 抢一次授权弹窗」——Mac 睡眠唤醒后尤其明显。现在 hub 的重连策略是：

| 机制 | 行为 |
| --- | --- |
| 单飞 + 代际守卫 | 任意时刻最多一条上游 socket；close/error 回调先校验 socket 身份，旧 socket 的迟到事件直接丢弃 |
| 指数退避 + 抖动 | `1500 → 3000 → 6000 → 12000`（默认 `maxAttempts=5`，第 5 次失败进 paused）；调大 `maxAttempts` 可继续 `24000 → 48000`，上限 `60000ms`。抖动默认 ±20%，硬上限 1/3（超过 1/3 会破坏相邻延迟单调递增） |
| 端口预探测 | 握手前先 TCP 探 `DevToolsActivePort` 的端口（500ms）；**未监听就不发 WS 握手**（授权弹窗只由 WS 握手触发）。端口必须是 1..65535 的整数，非法即报错，**不会静默回落 9222**（开发机上 9222 常另有 Chrome，回落会连错浏览器） |
| 端口探测与握手都跑不起来 | 连续 5 次进 `paused(failures)`，不再自动发起 WS；只有客户端显式请求（ensure / 首个 `/cdp`、`/attach`、`/cookies`、`/page`）才放行一次新尝试，带 3s 冷却，失败立刻回 paused |
| **授权类失败**（P2） | TCP 可达但握手没成功（无 101 / 101 前被对端关闭 / 握手超时）→ **第 1 次就 `paused(auth)`**：这类失败等一会儿不会自己好，重试只会多弹一次窗。之后只有客户端显式请求（冷却 **30s**，比普通重试严 10 倍）或端点（端口/uuid）变化才放行一次尝试 |
| 懒连接 + 空闲断开 | 10 分钟没有客户端需求就主动断开并停在 `paused(idle)`；`/events` 的活跃订阅者（含每 15s 的 ping）会续期需求，不会因为「只订阅不发请求」被饿死 |
| keepalive 看门狗 | `Browser.getVersion` 发出后 10s 无回包/报错即判半开，`close()` 走统一重连路径（不再吞掉错误）；keepalive 单独计入 `keepalives`，不污染 `requests` |
| 唤醒处理（P1） | 时间差 > 120s 视为系统睡过 → 重置退避并**最多重建一次**；且必须「有新鲜需求（120s 内有客户端请求）」或「唤醒前处于 ready」，否则保持 paused——**绝不为「探测」去握手**。`SIGCONT` 是进程级广播（`fg`/`bg`/`kill -CONT` 都会发），只当提示，必须由时间差证明真的睡过；`paused(auth)` 永不被唤醒解除 |
| 结构化日志（脱敏） | 每次（重）连接尝试一行 stderr：`[cdp-hub] upstream attempt attempt=2 delayMs=1500 portListening=false endpoint=127.0.0.1:9222 source=DevToolsActivePort`。日志与 `health.lastError` 里 `<uuid>` 只保留前 8 位，home 目录缩成 `~` |

`GET /health` 不再恒为 `ok: true`——`ok` 就是上游真实就绪状态，并新增排障字段：

```json
{
  "ok": false, "hub": true, "pid": 12345,
  "ready": false, "paused": true, "pausedReason": "auth",
  "attempts": 1, "nextRetryMs": null, "endpointChanged": false,
  "lastError": "WebSocket 握手失败（127.0.0.1:9222）：HTTP/1.1 403 Forbidden",
  "connects": 3, "disconnects": 3, "requests": 0, "keepalives": 0, "errors": 1,
  "upstream": "ws://127.0.0.1:9222/devtools/browser/<uuid>", "source": "DevToolsActivePort",
  "profileDir": "…", "uptimeSec": 128
}
```

`pausedReason` 取值：`failures`（网络/端点类连续失败）、`auth`（授权未获准）、`idle`（空闲断开）。

#### 工具输出契约（`output.schema`）

宿主的 `output.schema` 是**声明了就一定校验**的：字段声明成 `{type:'string'}` 而实参是 `null`
时，调用会整体失败（`tool "chrome_hub" returned invalid output: "value.pausedReason" must be a string`），
工具在正常状态下直接不可用。所以插件的契约定在 `browser-plugin/src/hub/tool-schemas.ts`：

- **可空字段一律显式可空**：`oneOf: [{type:'string'}, {type:'null'}]`（宿主 DSL 原生支持，
  TS/Py SDK 分别渲染成 `string | null` / `Union[str, None]`），不靠 `additionalProperties` 蒙混、
  也不用 `''`/`-1` 之类哨兵值。
- **形状恒定**：`hubStatusOutput()` 把 `HubStatus` 归一成固定字段集，不适用就是 `null`——
  `ready` / `paused(auth)` / `paused(failures)` / 退避排期中 / `paused(idle)` / `connecting` /
  无上游 七种状态字段集合完全一致，脚本不会踩到 `undefined`。
- 覆盖的工具：`chrome_hub` `chrome_cookies` `chrome_page` `chrome_cdp` `browser` `verify_page`
  （后两个是同一类缺陷：`verify_page` 没截图时 Python 报告给 `screenshot: null`）。
- 契约测试在 `test/browser-plugin/lib/hub/tool-schemas.test.js`，用**宿主自己的校验器**
  （`valueSchemaSpecToJsonSchema` + `assertSupportedJsonSchema` + `validateJsonSchemaValue`）
  逐状态验证；真实状态来自真实 `CdpUpstream` + `composeHubStatus`。

其余路由（`/cookies` `/targets` `/json/version` `/json/list` `/cdp` `/attach` `/events`）的路径与
返回结构保持不变。

重连行为的回归测试在仓库根 `test/`（`node:test`，不联网、不碰真实 Chrome、时间参数压缩到毫秒）：

```bash
npm test            # = node --test test/
node --test test/   # 86 个用例：upstream / server / index / ws / platform
```

### Figma WS 静默捕获（零 REST API）

扩展 v1.4.0 起，打开/刷新任意 `figma.com/design|file|proto` 页面时，会在后台静默捕获
编辑器 WebSocket 的 Kiwi 二进制帧（`fig-wire` schema 帧 + 最大数据帧），**只暂存内存**，
不自动下载；页面右上角出现「⬇ 下载 Figma 帧」按钮，**点击后**才写入
`~/Downloads/figma_ws/`（v1.6.0 起同名文件自动覆盖）：

- `frame_0000_recv_<size>b.bin`（schema）
- `frame_0001_recv_<size>b.bin`（数据）
- `last_capture.json`（清单：时间 / URL / 帧文件）

捕获不控制浏览器、不调用 Figma REST API。消费端可用
[dsh-figma-reader](https://github.com/jackchen13755/dsh-figma-reader) 仓库里的
`scripts/read-figma-ws.mjs` 解码成节点报告：

```bash
node scripts/read-figma-ws.mjs Zh9LpkjKgNrwuBITsD5d6g 8049:4704
```

实现：`extension/figma-ws-content.js` 注入 `extension/figma-ws-hook.js`（MAIN world 包装
WebSocket），捕获完成后注入浮层下载按钮；`extension/background.js` 暂存帧，
收到 `figma-ws-download` 消息后经 `chrome.downloads`（`conflictAction: 'overwrite'`）保存。

## 说明

- 扩展后台通过 `chrome.alarms` 兜底恢复轮询；守护进程长轮询 25s，转发请求超时 30s。
- 扩展必须登录目标站点，转发才会带上对应 Cookie。
- 控制与转发都走守护进程 9317，统一在扩展 `background.js` 里完成（左键打开页面、右键版本/更新/重启/停止）。
- 版本检查与更新也走守护进程 9317：`/version`、`/update-check`、`/update`、`/update-status`。
- 三个组件里，只有 DSH 插件包的 `fetch_page` 工具是会话级挂载；守护进程（launchd）、扩展都是常驻的。

## 开发：`ctx.shell` 前台执行接口（易漂移，别再踩）

两个插件（`dsh-plugin/`、`browser-plugin/`）都通过 `ctx.shell` 执行 curl / browser-harness。
这个接口**换过一次形**，而 devDependency 一度钉在旧版本上，所以类型检查过得去、运行时才炸——
升级 DSH 后 `fetch_page` 报 `ctx.shell.run is not a function` 就是这么来的。
两个包现钉的版本并不相同：`browser-plugin` 钉 `0.3.0-rc.1`（只有 `resolve`+`execute`，两代接口都兼容），
`dsh-plugin` 仍钉 `^0.1.2-rc.1`（旧接口），尚未随宿主升级。

| 版本 | 前台执行 | 结果投影 |
| --- | --- | --- |
| `0.1.1-rc.2` / `0.1.2-rc.1`（旧宿主） | `run(spec): Promise<ShellRunResult>` | 直接 resolve 结果 |
| `>= 0.1.7`（当前 DSH 运行时） | `execute(spec): Promise<ShellExecution>` | `await handle.result()` |

两处都走同一个 `runForeground()`（`src/index.ts`）：**优先 `execute()`+`result()`，回退旧 `run()`**，
这条回退链由 `runForeground()` 保证；其中 `0.3.0-rc.1` 有本机离线用例覆盖，`0.1.x` / `0.2.x`
只是 peer 声明范围内、未逐一验证。

改动这两个文件后请跑离线回归（不需要真浏览器/守护进程）：

```bash
node scripts/smoke-seam.mjs
```

它用假 `ctx.shell` 分别模拟「新接口（只有 execute）」「旧接口（只有 run）」「两者都没有」三种形态，
驱动真实的 `fetch_page` / `browser` 工具，并检查调用方传入的 `timeoutMs` 没有被写死覆盖。
（旧接口形态就是当初的故障现场：`run` 不存在时工具返回 `转发失败: ctx.shell.run is not a function`。）
