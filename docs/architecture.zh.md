# PAX Console 代码结构与接入说明

外部创建会话的提示条可以关闭。独立的 Zustand session-notice store 仅在浏览器中按用户、agent、session 保存隐藏选择；不保存正文或会话元数据，也不改变 source、同步策略或运行行为。其他会话和账号仍显示各自提示。

## Agent search scope and turn authorization

Ordinary agent tool searches explicitly carry
`scope: {agent_ids: ["self"], session_ids: ["*"]}`. The authenticated caller's own
sessions are available by default. Cross-agent or workspace searches need a
turn-scoped expansion. This tool request scope is separate from the user-facing
conversation request's `search_access` preauthorization field.

`TurnSearchAccess` carries `queries`, `agent_ids` and `session_ids`, each a single
`*` or a bounded explicit list. Agent scope also accepts `self`. Expansion scopes
and old authorization records missing `agent_ids` default to all the user's
agents, matching Manager. `TurnSearchAccessSettings` appears as Session search
access (会话搜索授权) in Home and SessionComposer. Its summary reads Only this
agent (仅当前智能体), Auto-approve requests (按需自动授权), or Next turn
preauthorized (下一轮已预授权). The automatic state requires an explicit agent
request; entering settings leaves next-turn preauthorization off.
The selection is local draft state for the next prompt, not a session permission
or a browser credential. Home passes it to SessionWorkbench. Normal sends,
queued prompts, queued edits and steering carry `search_access`; initialization
and native approval resumes do not. Acceptance clears only the captured scope,
preserving later edits and failed-send retries.

Manager approves explicit `search_access` before dispatch and revokes extra
access at turn end while leaving default own-agent access available. Without
explicit preauthorization, PAX auto approve does not create a wider grant at turn
start. Cross-agent search still returns 403 until an explicit
`workspace_request_access` is approved. Explicit `pax:auto_approve` immediately
approves those expansion requests; a narrower initial scope is not an upper
limit under that automatic request policy. E2EE requests do not carry this
Manager-visible permission.

`SessionSearchApprovals` uses server-side workspace/search, pending status and
agent/session/turn filters. Its query key includes all identities under the
approvals invalidation prefix and cancels old-turn fetches. A separate
nonblocking panel displays the requested agents, queries and sessions and offers
Allow this turn / Deny. Decisions never call `resumePermission` because no native
ACP permission is paused. Expiry follows active-turn identity, not only
`expires_at`. Authorization records belong to Manager; no per-search audit is
introduced.

Both the session panel and Home Inbox exclude pending search requests with
`grant_revoked_at`, terminal status, or `expires_at` at/before the latest query
snapshot. The session panel also schedules its next pending deadline so expired
controls disappear without waiting for another poll. Missing `expires_at`
permits a request without a pending time limit; the turn boundary remains
authoritative. The filter reads `approval.expires_at`, not an earlier deadline
in `request_body`; approved records are not pending cards. No timeout setting is
added to the preauthorization editor.

## Settings 设置工作区

### 一键创建托管沙箱

桌面和手机首页在首次连接智能体的引导旁显示创建入口。首页的「我的沙箱」进入 `/sandbox`。
`/settings/devices/add` 提供普通设备配对。沙箱入口通过同源 `/api/pax/api/v1/sandbox` 请求区域
Manager。GET 返回 404 时隐藏入口，返回 `{ "sandbox": null }` 时允许创建。用户点击后
发送无参数 POST，由 Manager 按当前账号排队并绑定 Node。「我的沙箱」、Agent 登录页和对应会话
使用原 Node 通过 `POST /api/v1/sandbox/resume` 恢复休眠或失败的沙箱。Manager 显示就绪而设备
确定离线时，`POST /api/v1/sandbox/restart` 带原 Node 和 Manager 返回的 generation 请求重启。
状态保存在按用户区分的
TanStack Query 缓存中，`queued` 和 `starting` 分开显示并轮询。API 确认宿主满载时显示等待运行名额，
启动失败时将 `reason_code` 映射为本地化提示，并提供重试。只有 `ready` 带确切的 `node_id`
时显示成功，刷新设备列表，并提供打开该设备或稍后添加 Agent 的链接。

### Agent sign-in 与会话认证恢复

`/settings/agent-sign-in` 在 Settings 的 Devices & agents 分组提供设备上原生 agent
CLI 的登录。Agent 类型选项来自该设备在 PAX 中已注册 agent 的 `agent_type`（`useNodeAgents`，
即 Manager 记录）去重后的列表，不会列出或探测设备上安装的工具。Agent 类型使用 PAX id，
如 `claude-code`、`codex`、`kimi`；旧链接中的 `harness=claude` 映射为 `claude-code`。
深链指定的类型未注册时选第一个已注册类型；设备没有已注册 agent 时显示空状态。链接没有指定设备、
账户又只有一台设备时直接显示这台设备；链接指定的或用户选过的设备不会被换成别的设备。
`agents-needing-sign-in.ts` 在页面打开时按在线设备和智能体类型各读取一次登录状态，页面顶部
列出其他需要登录的"设备上的智能体"，点一下切换过去；正在显示的那一个由下方卡片报告，
在本页登录成功后不再列出。页面分为账号卡（状态、邮箱、
套餐与凭证方式标签，以及唯一的 Refresh，同时刷新登录状态和用量）与单独的 Plan usage 卡。
登录方式按账号命名：Claude Code 为 "Claude account (Pro / Max)" 与 "Anthropic Console (API
billing)"；Codex 为 "ChatGPT account"（device code）、"OpenAI API key" 与 "Access token"，
各带一句说明。已登录时登录控件收起在 "Re-authenticate" 后，默认沿用当前凭证的方式（Claude
Code：`auth_method` claude.ai → subscription，api_key → console；Codex：chatgpt、api_key、
access_token），需要粘贴 key/token 时先展开输入框，否则直接开始；"Use a different method"
展开方式选择。auth status 返回
`unsupported` 时提示该 Agent 类型暂不支持登录，并隐藏登录控件。页面打开只读取状态，开始、提交和取消均需用户操作；
即使本地返回 logged_in，也保留 Re-authenticate，因为这不能证明 provider 会接受请求。
设备来自用户授权的 `useNodes`；深链指定的设备不存在或离线时不会改选其他设备。

「智能体登录与用量」、Agent 连接引导和会话输入框上方共用免费额度控件。通过同源 `GET /api/v1/starter`
读取区域 Manager 返回的 `sandbox_model_access`。仅当 Node 匹配、当前 harness 在允许列表中，
且所选 Agent 已连接时提供「使用 Pax 免费额度」。旧 Manager 的 `enrolled_node` 和 `starter`
仍支持已登记沙箱的 Pi。`sandbox_model_access.agents` 分别报告各 Agent 的状态，同一账户的
Agent 共用额度上限。多个同类 Agent 时可选择租约目标，点击后才用
`POST /api/v1/starter/wake` 提交 `node_id` 和 `agent_id`。TanStack Query 按用户缓存并刷新状态，
直到 Manager 确认所选 Agent 已就绪。个人服务商登录独立保留，模型凭证由托管运行时持有。
会话输入框上方展示所选 Agent 的开通入口、配置进度以及失败时的处理入口。
「智能体登录与用量」显示 `agents[].enabled` 持久授权，与当前运行实例的状态独立。
`POST /api/v1/starter/revoke` 使用同一 Node 和 Agent，沙箱离线时也可撤销。

成功状态可选携带原生工具返回的 `account`：`email`、`display_name`、`organization` 和
`plan`。绿色凭据状态下优先展示账号邮箱，否则展示姓名；组织与套餐为可选次要说明。
不能拿 PAX 用户或 auth_method 推断登录身份。API key / access token 未提供账号时明确
提示该登录方式不报告账号信息；旧 daemon 或缺少元数据时显示账号信息不可用。账号数据
仅留在当前挂载的临时登录状态中，开始新登录、非成功状态、查询错误以及设备/Agent 类型
切换后不再展示旧身份；不增加持久化或 Query/Mutation cache。

检测到凭据（绿色状态）或该 Agent 类型不支持登录时，同一区域在状态行下方以整行宽度挂载
Plan usage（`agent-usage.tsx`）。它通过 TanStack Query 的 `useNodeHarnessUsage` 单独读取
`nodes/:node_id/harnesses/:harness/usage`（GET，no-store）；query key 含用户、设备和
Agent 类型，staleTime 60 秒，窗口聚焦不重取、不重试、不持久化，账号卡的 Refresh 通过面板的 `refreshKey` 重新读取。用量不含
凭据，可以进入 Query cache，但不混入登录 challenge、授权码或密码等临时状态。

Plan usage 完全由数据驱动，console 不含针对某个 harness 的用量代码。`available` 的
`items` 每项一行，直接使用 item 自带的英文 `label`：`percent` 显示以 label 命名的无障碍
meter、`N% used` 和距 `resets_at` 的时间（"resets in" 前缀仅在 `sm` 断点以上可见，读屏始终
可读）；`amount` 有 limit 时显示 meter 和 `used / limit 单位`，否则显示 `used 单位`，
`usd`/`eur`/`cny` 保留两位小数并显示币种代码，`credits`/`tokens`/`requests` 显示整数和单位词；
`status` 显示 label 和简短 `value`（如 Extra usage `off`）。未知 kind 直接跳过。进度条优先使用
item 的 `severity`，否则 80% 起为 warning、100% 为 critical。标题行放 `observed_at` 更新时间
（重新读取时显示 "Updating…"）。既不支持登录、用量也为 `unsupported` 的 Agent 类型隐藏用量卡。`unsupported` 表示该登录方式没有套餐额度；`unavailable` 按 `error_code` 提示用
`harness_label`（缺省时格式化 Agent 类型）命名的工具需要更新（`cli_unsupported`）、更新 PAX
（`daemon_unsupported`），其余显示暂不可用。用量加载中或失败都不改变登录状态文案、绿色勾和
Re-authenticate；切换设备或 Agent 类型不会显示上一台设备的用量。paxd 与原生 CLI 各自缓存约
一分钟，数值最多可能延迟约两分钟；`observed_at` 是 paxd 完成读取的时间。

`agent-sign-in-settings.tsx` 管理选择和密码输入，`agent-sign-in-flow.ts` 管理当前页面
临时状态和轮询，`agent-sign-in-methods.ts` 是各智能体类型支持的登录方式表。普通设备数据仍由 TanStack Query 管理；登录 challenge URL、设备码、
授权码、API key 和 access token 不进入 Query/Mutation cache、Zustand 持久化、
浏览器存储或 durable command。密码输入在发送前立即清空；状态/attempt 变化、错误和卸载
也会清除。只展示已知错误文案，链接仅允许原生流程支持的 HTTPS provider host/path，
并使用 `noopener noreferrer` 和 no-referrer。

同源 API helper 使用 no-store，调用用户下的
`nodes/:node_id/harnesses/:harness/auth/status`（GET）和 `.../auth/login`（POST）。
Manager 验证设备所有权后转发已认证的 node-control；start/submit/cancel 的成功响应仅表示
操作已接受，最终登录结果通过临时 login handle 轮询。主动刷新按当前拥有者的最新 attempt
重新查询，以兼容 daemon 重启后旧 handle 消失。无需也不能查询 durable command journal。

会话中的实际 session/runtime error 可链接到此页面，携带 `node_id`、`harness` 和原始
会话 `session_id`；只有原始会话 ID 用来生成固定的 Home `/?session_id=...` 返回链接，
绝不能混用原生登录 attempt handle。检测不读取 assistant 正文或 tool output；仅有通用
JSON-RPC `-32000` 不算认证失败，必须匹配已知 Authentication required 或明确 OAuth
错误。凭据范围是 paxd 的系统账号/配置环境；登录不会自动重启或打断 agent，会提示用户
回原会话重试，必要时等 agent 空闲后显式重启。

### 设置布局与导航

`settings-catalog.ts` 是唯一的设置目录：六个分组、十二个入口及用途说明。桌面侧栏和
`/settings` 总览页都由它渲染，所以桌面和手机看到的是同一份目录、同样的分组。
`/settings` 在所有屏幕宽度下都是总览页；桌面另有专用侧栏，手机通过总览和逐页返回导航。
Advanced settings 分组在总览里是一行，打开 `/settings/advanced` 目录（API keys、
Manual device registration）；侧栏直接列出这两项。

入口的可见性统一由 `use-settings-visibility.ts` 决定：Administrator 分组（Runtime
configuration、Service status、Customers、Push subscriptions、Summary developer）跟随
`canSeeAdminFeatures`，其中 `/admin/*` 页面算作设置路由，显示设置侧栏，工作区侧栏和手机底栏
不再列出它们；管理员开启“预览用户视图”时同样隐藏；Allowed actions
只在账户存在未撤销的 approval grant 时出现（网页端只提供一次性审批，长期授权来自提供
更大范围选项的客户端，这里是撤销它们的入口），路由本身仍可直接访问。
Secretary、Notifications、Voice input 在目录里声明了 `feature`，只有 `useFeatures`
报告该功能对当前账户开启时才列出；对应路由用 `FeatureRoute` 包裹，未开启时回到总览。
是否开启由 Manager 的功能开关决定，Manager 也会独立拒绝这些功能的接口调用。

右上角账户菜单显示当前账户和账户区域（`features/region/account-region.ts`，未启用
区域时不显示），之后依次是“语言”分组、Settings 与 Contact us、Reload 与管理员的
Preview as user、Sign out。`/settings/language` 修改的是同一个界面语言偏好，并显示账户区域。

My devices（`resources/my-devices-page.tsx`）把设备和智能体合成一页：每台设备一张
`DeviceCard`，其上的智能体列在卡片里，在线设备在前，离线设备保留。普通用户只看到名称、
在线状态和智能体账户是否已登录，不显示标识符和版本；可重命名、更新、删除设备，可打开
智能体设置（`AgentSettingsDialog`：名称、说明、同步本地会话、同时运行的会话数）、登录页、
重启和删除。同步与会话数保存在设备上，只有设备在线时才能修改。登录状态按设备和智能体
类型各读取一次，只保留是或否；设置总览和登录页用同样的读取结果（`agents-needing-sign-in.ts`）
指出哪台设备上的哪个智能体需要重新登录：总览逐条写出"智能体 on 设备"（最多三条，更多时写两条
加剩余数量），该入口直接打开第一条对应的设备和智能体类型。`/nodes/[id]`、`/agents/[id]` 是只给管理员的运行信息页，
`ResourceDetailRoute` 会把其他人送回 My devices。

请求失败时用 `components/ui/error-notice.tsx` 的 `ErrorNotice` 展示：`features/api/public-error.ts`
把错误转成用户能照着做的一句话（登录过期、已不存在、被修改、请求过多、服务异常、网络不通），
服务端原文只给管理员看；只有 400/422 这类“输入被拒绝”的原因会展示给所有人。界面自己写好的
提示用 `UserMessageError` 抛出，原样显示。撤销 API key 和 Allowed actions 前都要二次确认。

确认后的操作失败时，把错误传给 `ConfirmDialog` 的 `error`：对话框保持打开，并在内部用
`ErrorNotice` 说明原因。操作成功但页面上只是少了一行时，用 `components/ui/success-notice.tsx`
的 `SuccessNotice` 说明结果；My devices 删除设备或智能体后显示“已删除 X”，直到开始下一个操作。

Manager 对 paxd 命令一律返回 202，paxd 是否接受只写在响应体里（`dispatch_error`、
`command_status`）。agent connection 类命令的响应要在 mutation 里经过
`features/devices/daemon-commands.ts` 的 `acceptedDaemonCommand`：无法确认设备收到，或设备
拒绝时，它抛出 `UserMessageError`，失败因此和请求失败一样走 `ErrorNotice`。自己跟踪命令记录的
流程（paxd 重启与升级、harness 升级、连接引导步骤）仍自行读取响应体。

设置页面复用 `SettingsPageHeader`，明确标题、用途与操作范围，手机保留原有标题布局。
设备/Agent 详情和加密配对旧路径仍保持所属入口高亮。`useDesktopSettings` 只用于通知页
在桌面和手机之间切换说明文字的布局。
项目保留内部项目列表和工作目录目标面板，通知订阅的核对中状态保持原有防闪烁规则。
设置项及子功能清单见 `docs/settings-inventory.md`。
`scripts/settings-workspace-browser.mjs` 的浏览器回归覆盖桌面/手机十个入口、总览、账户
菜单、当前入口高亮、手机逐页返回、管理员与长期授权入口以及横向溢出；Agent sign-in 另有
五种登录方式的组件回归。数据使用明确夹具。

## 通知订阅管理看板

`/admin/notifications` 与 Customers 位于同一管理员导航组，两页共享顶部切换。
手机沿用 Customers 底部入口。前端继续使用有效管理员视图，Manager 独立鉴权。
数据通过同源 `/api/pax/api/v1/user/self/notification-subscriptions` 获取，原有区域
Worker 聚合 US/HK，并分别保留区域更新时间、故障状态和分页游标。

看板展示筛选后的全量统计和设备订阅列表。订阅状态、客户端最后上报的通知权限、
投递结果分开展示，不能把已启用订阅当成设备在线，也不能把服务商接受当成用户已读。
没有投递记录时明确显示 No delivery attempts，不补造数据。用户详情跳转保留合并前的
`(region, user_id)`；不同区域的 receiver 不按邮箱合并。列表和详情均不返回 endpoint、
密钥或原始服务商响应。

`features/analytics/use-subscriptions.ts` 复用有焦点才刷新的调度器。TanStack Query key
包含管理员身份、筛选项和区域游标；筛选变更重挂结果组件并取消旧请求。区域故障可以
保留明确标记为过期的快照，鉴权失败隐藏旧数据。排队但尚未尝试的任务显示 Not attempted yet。

用户在 Settings → Notifications (`/settings/notifications`) 为当前浏览器或安卓壳单独开启
通知。只有点击开启时申请系统权限；等待根作用域 `/push-sw.js` 激活后才调用 PushManager。
公开配置和本人接收端元数据使用 TanStack Query；localStorage 只保留所属用户、receiver ID、
key ID 和本地开关，不存 endpoint 或加密密钥。登录后的前台修复不会再次弹权限，尊重服务端撤销，
失效订阅或公钥变更时重新订阅，跨账号先解除旧绑定。退出前执行有时限的撤销与取消订阅，随后
继续原有网关表单退出流程。

通知设置把“核对中/未知”与“已关闭”分开。确认结果绑定当前用户客户端和配置快照版本；
即使查询缓存已命中，也要等设备订阅核对完成才允许 Enable。核对失败保持未知状态并提供刷新。
确认启用后刷新接收端元数据；绑定或接收端快照暂时缺失时显示确认中，不把它当成可重新启用。
浏览器审计在保留查询缓存的客户端导航后阻塞核对，并观察 DOM 变化以捕获按钮短暂可点的问题。

Service Worker 只处理推送、点击和订阅变更，不拦截 fetch 或缓存认证响应。普通会话通知展示
Manager 提供的本轮最后一段回复短预览，最多 200 个 Unicode 字符；缺失时使用通用提示。
负载可选 occurred_at 为原始事件的 Unix 毫秒时间，Worker 验证后仅传给系统通知 timestamp，
标题和正文不增加时间文案。Chrome 安卓系统通知可显示原始发生时间；缺失或无效字段保留
浏览器默认时间。此字段不用于清理未读通知，不改变已读清理和投递期限。
新增 `approval.required` 类型用于等待用户审批的请求，标题为 `Approval needed`，
正文为 `Your session is waiting for your approval. Tap to review the request.`。
点击后进入对应会话查看请求，再由用户作出决定；推送点击不提交审批。Manager 在请求创建及
投递前检查 Pax Auto Approve、待审批状态、到期时间和会话归属；已保存授权自动处理的请求
不进入人工待审批路径。设置页只在 `approval_required_enabled` 为 true 时展示相关说明。
通知统一跳到 Home 的 `/?session_id={encoded_id}`，由 Home 解析会话的 node/agent 并加载工作台，
再次经过正常会话鉴权。Worker 把旧的 `/sessions/{id}` 通知链接也转换成 Home 地址；
测试通知仍跳到通知设置页。先部署兼容两种链接的 Console，再部署生成 Home 链接的 Manager。
优先复用已经打开的对应会话，先聚焦再导航；窗口关闭、导航失败或返回空值时打开对应地址。
Worker 的 Client.url 是文档创建时的地址，Home 用 replaceState 切换会话后它仍可能保留旧值。
因此点击通知始终实际导航到目标地址，即使 Client.url 看起来已匹配也不提前返回；
这会重新导航/加载已打开的目标，避免只聚焦后仍停在另一个会话。浏览器回归覆盖打开 A、
同文档切换到 B、再点 A 通知的场景，并核对实际 URL 和文档内容。
只复用顶层同源窗口。浏览器审计使用真实 Worker 和窗口导航，但显式模拟 OS 聚焦权限，
不代表系统通知点击验收。测试按钮调用真实队列接口；
排队、服务商接受和设备实际显示分别表述。配套 Manager 在持久化普通会话的成功结束响应时，
把结束记录、去重标识和各接收端任务放入同一事务；页面关闭后仍可发送。发送器配置就绪后，
`turn_completion_enabled` 为 true。加密会话暂不支持自动结束通知，设置页明确说明此范围。
安卓通知栏的 `badge` 单独使用透明底白色 PAX 标志 `pax-notification-badge.png`，由原始
SVG 生成并针对 24 dp 显示加粗；带背景的应用图仅用于通知大图标。需要 Manager 配置稳定的
VAPID 公私钥和 contact，前端只读取公钥。浏览器检查使用明确的测试夹具，不代表安卓真机收包。

普通会话的通知已读清理只作用于当前设备。工作台先确认持久化历史存在该 turn 的结束标记、
最终回复与已渲染内容一致，再用时间线滚动容器内的 IntersectionObserver 观察回复末尾。
只有页面可见且聚焦、末尾进入可见区时才清理；打开应用、收到结束信号或仅看见长回复开头都不算已读。
页面按 Manager 现有 v1 规则计算通知 ID（Go JSON 的 user/agent/session/turn 数组经 SHA256），
只把这个不透明 ID 发给 worker，不新增服务端接口。Go 生成的测试向量固定跨语言转义规则，
后端 stableID 规则的变更需与 Console 协调。
Worker 使用 getNotifications/close 精确关闭匹配 tag，在 IndexedDB 中保存最多 512 条 ID/已读时间，
活动时淘汰超过 24 小时的记录，以处理通知晚到和 worker 重启；不保存回复内容，不同步其他设备。
晚到通知仍先调用 showNotification，再检查已读记录并关闭。存储不可用时保留晚到通知；
对明确已读的当前通知仍尝试关闭。其他会话、更新一轮和手动测试通知均保留。
`scripts/notification-dismiss-browser.mjs` 用真实工作台、可见性判断、worker 通信及 IndexedDB
覆盖这些路径，用户/历史/系统展示使用明确测试夹具，不宣称真机系统通知验收。

## WorkOS 登录链路

生产登录入口是 `/auth/login`。区域网关（Worker 或区域直连服务）负责 PKCE 回调、加密的 HttpOnly
会话 cookie、续期及退出；Next.js 和浏览器存储不保存 WorkOS 密钥。退出使用同源
表单 POST `/auth/logout`，由网关清理 cookie 并重定向至 WorkOS 注销会话。
已有 `NEXT_PUBLIC_PAX_LOGOUT_URL` 仅作为旧部署的 GET 退出覆盖配置。

首次登录只允许经过 WorkOS 验证的邮箱绑定原有目录身份；绑定后以 WorkOS 用户 ID
识别账号，保持原 PAX 用户 ID、区域和资源归属。REST 和 WebSocket 经过当前配置的同源网关，Manager 验证区域网关签名和原有资源权限。前端切换应在 Worker 与两区 Manager
部署并验证后进行；源代码发布不代表生产认证已切换。

区域初始化或 AuthGate 返回 401 时，自动 replace 到 `/auth/login?returnTo=...`，
保留相对路径、查询串和 hash，登录前不挂载账号请求。sessionStorage 中仅存储跳转时间戳，
15 秒内避免自动重复跳转；手动登录链接始终可用。区域初始化成功后清除该标记。
区域服务故障仍保留错误信息和重试按钮。
AuthGate 遇到账户查询失败或缺少账户资料时，显示本地化提示和「重试」按钮。
底层错误文案和 API 路径留给诊断。确认认证失败时才由 SignInRedirect 发起登录跳转。
首页按当前账号的协作权限轮询收到的信封和团队邀请。权限缓存过期时，首页会静默处理
这两项可选请求的功能拒绝。

AuthKit 生产品牌源文件位于 `branding/workos/`，通过
`node scripts/workos-branding-payload.mjs` 构建无密钥的 updateAppBranding JSON，
脚本不自动发布。显式发布到生产 branding ID 后检查中英文、桌面、手机和注册页。
桌面使用品牌介绍与表单双栏，手机隐藏介绍栏。全站使用中性雾面炭灰、柔和灰白和中性灰强调色。
品牌配置不修改登录提供商、邮箱验证或 MFA 策略。

## 公开公司说明与政策页面

`workers/public-pages/` 是独立的 `pax-public-pages` Cloudflare Worker，提供
`/about`、`/privacy`、`/terms`。`/about` 用作 OAuth 应用主页，链接两份政策和现有
中英文产品介绍页。页面是无脚本、无账号请求、无数据库绑定的静态 HTML；不进入
Next.js 的 RegionGate。路由配置仅覆盖这三个前缀，handler 再限制精确路径与
GET/HEAD，不识别的相邻路径返回 404，不转发到 Console 或 Manager。
工作台、API、现有 regional Worker 和 Access 策略不由该模块修改。
Console 镜像发布不更新此 Worker；部署、回滚和无登录验收见该目录 README。

## Harness 与 ACP adapter 升级

目标版本可留空，默认 latest；paxd 通过 paxl 解析一次后固定版本，前端从命令结果展示实际安装版本，刷新后可恢复。
节点详情的高级设置通过 `NodeHarnessUpgrade` 分别升级 Claude/Codex/Pi CLI 和 ACP adapter。
前端提交 latest 或指定的精确版本；ACP 更新需要选择运行中的 daemon connection，CLI 更新不传 connection。
Claude/Codex 的受管理 ACP 绑定明确的原生 executable，CLI 更新后验证新进程的 runtime 版本。
Pi ACP 0.7.0 起由 paxd 绑定 Pi CLI 所在 SDK，CLI 升级后重启并验证实际 SDK 版本；显式指定 PI_ACP_SDK_ROOT 的连接保持独立安装。请求经过同源 API proxy，
调用 `POST /api/v1/user/:user_id/nodes/:node_id/harness/upgrade`，复用现有 command 查询与
`received → applied/failed` 状态。收到 ACK 只表示已接收；只有 paxd 完成安装验证及所需的
ACP 新进程握手后才显示成功。command_id 在提交前写入浏览器存储，刷新后继续查询，重试沿用
同一个 ID。paxl 负责本地安装，paxd 负责等待任务结束、重建进程和失败恢复；Manager 负责鉴权及转发。
支持直接 symlink 入口的 npm 全局安装和 Claude 官方原生安装。原生 Claude 需要更新后的 paxl：校验官方下载的大小和 SHA-256，并独立保存旧 binary 供回滚；继续复用现有 command、重启和 runtime 版本验证。Homebrew、npx wrapper 暂不支持。

## 用户分析看板与焦点轮询

`/admin/customers` 展示美国、香港两区的账号、访问记录、真实 agent 绑定和消息使用情况。
仅管理员可见，预览普通用户时隐藏；Manager 在服务端再次校验管理员权限。
浏览器只请求同源 `/api/pax/api/v1/user/self/customer-analytics`，Worker 使用原始身份
并发读取两个固定区域，不进行 D1 查询或账号创建。任一区拒绝授权则整次请求失败；
区域故障时保留该区旧值和更新时间，不把故障当成零用户。账号按规范化邮箱去重。

看板每 15 秒刷新一次，但必须同时满足页面可见、窗口获得焦点、在线且组件仍挂载。
失焦、隐藏、pagehide、离线或卸载立即清除定时器并取消请求。恢复焦点按新鲜度
最多请求一次，不补发历史轮次。错误指数退避，鉴权错误停止。筛选、搜索和详情不发请求。
TanStack observer 禁用自动 mount/focus/reconnect/retry，调度器是唯一请求入口。
全局 QueryProvider 的 focus listener 也包含窗口焦点，避免已有 shell 轮询在失焦窗口继续。

已登录 Console 的访问记录每分钟最多上报一次，同样只在前台有焦点时执行。
新表 `customer_visits` 记录首次和最近访问；旧的 `last_seen_at` 不用于推断访问时间。
历史未知值保留为 Unknown。加密消息只能确认存在活动，不推算用户发送条数。
普通账号筛选表示排除管理员，不把权限角色当成内外部客户分类。

## 模型网关额度管理

`/admin/model-gateway` 在当前 Settings 目录的 Administrator 组增加独立入口，
与 Runtime configuration 并存，并复用 `AdminAnalyticsNav`。有效管理员视图控制
导航及查询挂载，Preview as user 和普通用户不发起管理请求；页面关闭或失去权限时
取消查询并清除对应用户缓存。现有 WorkOS 认证、区域选择、功能开关和通用配置后台不变。

`src/features/api/hosting-admin.ts` 通过既有同源 `/api/pax` client 请求当前账号所属
区域的 `GET/PATCH /api/v1/user/self/hosting-admin`。上线前需先部署配套 Manager
路由和持久化 store；托管关闭、总池为零或全部模型停用时仍可管理，打开页面不会发起生成。
独立 `HostingQuota` 类型和预算格式工具不依赖免费 Agent 或沙箱生命周期模块。

TanStack Query 持有按用户和筛选条件隔离的管理快照，包括月度总池、用户额度、模型
策略、请求结算和审计记录。表单仅在组件内保存未持久化草稿及起始 revision，明确保存
才提交，不自动重试。409 刷新快照并保留草稿，重新加载表单后才能再保存。模型变更
同时提交 `expected_model_base`，上游模型配置改变时必须重新确认。供应商与上游模型
身份只读，密钥、提示词及供应商响应正文不进入管理接口。金额按整数微美元传输，
月度重置周期由 Manager 决定。界面复用当前英文与简体中文翻译机制。

月度 token 上限可选，设为 0 表示不限 token。用户额度摘要以
`quota.granted_tokens === 0` 判断，显示 token 不限并继续展示已消费及预留 token；
此时 `remaining_tokens` 的 0 是占位值，不表示耗尽。金额预算及共享总池仍然生效，
正数 token 上限沿用原有含义，默认额度及用户单独额度的编辑表单均有说明。

总池标签按金额区分有余额、预算为零和已耗尽，与托管启用状态分开展示。
`pool.available` 同时受运行配置和账期影响，不能据此认定资金已消费；存在余额但
不能请求时展示独立说明，不修改额度或启用状态。

新增模型以 OpenRouter 实时模型目录搜索为主。浏览器通过既有 `apiFetch` 请求
`GET /api/v1/user/self/hosting-admin/catalog?provider=openrouter`，正常配置下同源
路径为 `/api/pax/api/v1/user/self/hosting-admin/catalog`。API client 统一处理配置的
base、凭据、取消、超时和 Manager `JsonResponse` 解包。WorkOS 会话由区域 Worker
解密，再为准确的方法、Manager 路径和区域签署身份声明；Manager 复用管理员鉴权。
不能绕到 Next BFF，浏览器也不自行复制 Cookie 或身份头。

公开 OpenRouter 请求、文本模型筛选、整数保守费率、输出上限及五分钟缓存均由
Manager 承担，鉴权后才读取缓存。浏览器不接触供应商密钥、URL 或路由；条件定价另有
提示。目录失败可重试，空目录如实显示，不伪造候选列表。OpenAI、Anthropic 的手填
入口为次要选择，实际连接来自可信服务端 provider profile。需先部署 Manager 的目录接口。

选择目录模型后填入上游 ID、价格和输出上限，管理员检查别名、安全策略等字段，
明确提交既有 hosting-admin 接口的 `model_create`。新模型始终停用，策略版本由
Manager 分配；保存目录项不表示供应商已接入或可以生成。重复身份 409 保留草稿并
允许修正；版本冲突 409 要求明确重新加载，并保留新增草稿。失去管理员权限会移除
草稿与目录查询。上线前必须先部署配套 Manager 新增接口及可信网关 provider profile。

## 运行时功能开关与配置后台

`src/features/flags` 提供 `useFeatures`、`useFeature`、`FeatureRoute` 和
`FeatureKey`，供导航、会话与设置模块复用。服务端布尔结果由 TanStack Query
请求 `GET /api/pax/api/v1/user/self/features`，query key 为
`["features", userId, previewAsUser]`，60 秒内保持新鲜，窗口重新聚焦时刷新。
管理员的 `previewAsUser` 来自现有 console Zustand store，开启时传 `?as=user`，
让 Manager 按普通用户计算，而不是在浏览器猜测试用名单或管理员阶段。
加载中和请求失败且没有缓存时视为关闭；重新读取失败时继续使用已有缓存。
仅 features 接口返回 404 时兼容旧 Manager，退回 `canSeeAdminFeatures` 的旧行为。

桌面和手机的 Collaboration 导航使用 `collaboration`，其直接路由也在挂载页面查询前
由 `FeatureRoute` 检查。会话工作台的 Knowledge
capsules/injections 使用 `knowledge_capsules`。浏览器和 Android 控制还在开发中：会话工作台的
Browser 面板、对话上方的浏览器访问请求、设备运行信息页的 Browser 区块和 `/nodes/[id]/browser`
使用 `browser_control`；会话的 Android 面板和设备运行信息页的 Android 区块使用
`android_control`。Customers、Push subscriptions、
Summary developer 和预览开关仍是管理员工具，继续使用有效管理员视图；
settings 的页面分类和各入口接入由对应模块负责。`FeatureRoute` 在初次解析时隐藏
内容，确认未开启后将 `/settings/*` 跳到 `/settings`，其余路由跳到 `/`；也可显式
指定这两个安全目标之一。它用于阻止直接访问未开启功能，不代替 Manager 的接口鉴权。

`/admin/config` 是管理员的运行时配置后台，包含区域选择、功能开关、服务配置和
修改记录。配置快照和审计记录属于 TanStack Query；区域、tab、编辑抽屉与表单等
客户端交互属于 UI 状态。后台使用登记表返回的类型、选项、来源、版本和热更新
能力，不在 Console 另设配置登记表。来源使用共享 `Badge` 展示。功能阶段为
关闭、仅管理员、指定用户试用和全部开放，切到关闭或全部开放时必须再次确认影响范围。

`FeatureStageControl`（`components/admin/config/feature-stage-control.tsx`）封装通用
`ui/discrete-slider.tsx`，在列表和编辑抽屉中共用四档刻度滑轨，表示开放范围，不表示流程或完成度。
列表始终以 Query 的当前生效值为准；拖动只预览，松手、点击其他档位或键盘提交后
打开同一个编辑抽屉，Edit 则沿用当前档位。只有保存成功后才更新生效值，取消或
关闭抽屉丢弃未保存草稿。确认弹窗的取消/Esc 只返回编辑，抽屉的取消/Esc 才关闭编辑。

滑轨的手势预览使用控件独有、非持久化的 `discrete-slider-store`，不能写入 Query 或发请求；选定档位、
试用名单、原因、双区选择等仍属于隔离且不持久化的 Zustand 编辑草稿。切离试用档位
仅隐藏名单输入，保留同一抽屉中的名单草稿，并明确说明当前档位不使用它。

所有请求都经同源 `/api/pax/api/v1/admin/config`，通过 `region=us|hk` 指定目标。
复用 customer-analytics 的可信服务端区域路由与身份转发，不让浏览器直接连接
Manager，也不改变账号归属；目标 Manager 使用既有 `foreignAdminTarget` 机制
独立验证管理员身份。两个区域应用配置时依次写入，各自使用该区的版本号并分别展示
成功、冲突或失败；部分成功不会被显示成整体成功。检查与重试只处理失败的区域，
保留成功结果，不重复写入已成功的区域。尝试后的操作类型与非密钥草稿保持固定，
通过“开始新修改”刷新当前区域后才能编辑并向全部所选区域发起新操作；恢复默认的
重试仍使用 DELETE。密钥重试需重新输入相同值。跨区复制只允许非密钥值。

保存、恢复默认和回滚都要求原因，并携带 `expected_version`。409 后刷新当前值，
保留冲突提示，不自动覆盖别人的修改；恢复默认调用 DELETE，回滚恢复指定审计记录
中的旧值。测试连接使用当前配置与未保存改动，不写入数据库。密钥只允许输入新值，
输入框始终不回填已有值；页面与修改记录仅展示 Manager 提供的脱敏值。

`console-checks.yml` 对 Console 全部 `src` 执行类型、lint 和测试检查，并对 flags
与 runtime-config 的 hooks/请求模块逐文件要求至少 80% 覆盖率；public-pages Worker
的 `node:test` 测试单独运行，避免被 Vitest 当成其自身的测试集。

这份文档给人读，目标是让新加入的人能快速理解：项目为什么这样分层、Cloudflare 本地开发为什么这样接、REST 和 WebSocket 后续应该怎么演进。

如果你改了关键架构、认证链路、目录结构、REST/WebSocket 协议、UI primitives 或 shell 布局，请同时更新本文和 `docs/agent-operating-guide.md`。

## 公开产品介绍与搜索索引

`/overview` 是英文产品介绍，`/zh/overview` 是简体中文版，主域名 `/` 仍为工作台。
两版共用 `src/app/overview/` 下的服务端页面、架构图和文案字典，通过普通链接切换，
不依赖 cookie 或浏览器语言跳转。内容容器分别设置 en / zh-CN，工作台和根文档仍为英文。
AppProviders 仅对这两个精确路径跳过 RegionGate；不挂载账号请求，进入工作台后仍
运行原有区域与身份检查。根 metadata 默认 noindex, follow，介绍页单独设置 index,
follow、自引用 canonical、本地化分享信息和 JSON-LD，并以 hreflang 关联中英版本
及英文 x-default。静态 sitemap 包含两个介绍页，侧栏 About 入口进入默认英文页。
生产 Cloudflare Access 需精确公开 `/zh/overview`，不能以 `/zh/*` 或整站替代。
路径、无登录验收与 Search Console 流程见 `docs/public-overview.md`。
域名、cookie 与浏览器加密密钥存储不迁移。

## 一句话模型

ConsoleLayout 通过 `useConsoleViewport` 统一按 visual viewport 调整 shell 高度和
顶部偏移，覆盖 iPad 外接键盘的小型辅助栏，不再靠 composer 底部增加键盘高度或
scrollIntoView 移动整页。尺寸更新合并到一帧并直接写 CSS 变量，不触发 React 重绘。
仅 console 挂载期间锁定文档滚动，工作区内部滚动；带 `data-viewport-scroll` 的
正文保留阅读位置或底部锚点。底部导航定位在 shell 内，双指缩放时不重排高度。
WebKit 触屏表单控件在平板宽度也至少 16px，不禁用用户缩放。

`SessionDraftInput` 独立订阅 Zustand 中每个字符的草稿变化；SessionComposer 仅
订阅是否有正文，发送、排队、Steer 时同步读取最新文本。Home 新会话草稿使用
内存 store 中按用户隔离的 `home:{user_id}` key，不再逐字重绘 Home 和会话列表。
草稿写入不做 debounce，输入法组合和快速发送不能丢字；命令补全仅滚动自己的列表。

Secret Channel 的主入口在已有 session 输入框的「＋」菜单，自动选择当前节点，普通/E2EE 会话均可用。弹窗复用节点详情的加密投递组件，不新增后端接口；成功后仅将临时文件引用、过期时间和不回显/使用后删除提示追加到原会话草稿，保留已有内容，用户确认后再发送。密码只在弹窗临时状态中，发送时清空，不进入聊天、Zustand 或 mutation cache；节点详情入口继续保留。

Session 标题、Project / Agent 和不可变 workspace 在顶部直接可见。重命名和
runtime reset 在更多操作中；独立的 panel-right 入口打开 Artifacts / Browser /
Knowledge（由 `knowledge_capsules` 功能开关控制），工具证据按上下文进入。手机为底部面板，桌面为右栏。
轮次底部仪表盘继续按上下文已用量/容量显示，不以单轮 token 推测占用率。

SessionSettings 统一承载新建/已有会话的配置和权限：手机为带遮罩的底部面板，
桌面为固定宽度 dialog。选项和权限确认在同一面板内导航，不叠加 dropdown 或
原生 select；SettingsRow / SettingsChoice / SettingsToggle 统一视觉和键盘操作。
局部 context 只保存当前设置页，配置值仍由既有 query/mutation 与权限状态负责。
普通选择提交后返回首页；高权限选择必须在面板内确认，取消/返回不提交。
切换页重置内部滚动和标题焦点，关闭后恢复入口焦点，重新打开从首页开始。
新会话开启 E2EE 时只短暂显示 2.4 秒的提示，持续状态留在设置入口的 Encrypted
文字与开关中，不长期遮挡 workspace。Agent 选择使用 portal popover 向下展开并
避让视口边界，避免被 composer 的 overflow-hidden 裁切；切换 agent 保留加密意图。
图片与浏览器预览的关闭按钮保留 aria-label，不附加 Tooltip，避免 dialog 自动
聚焦关闭按钮时留下持续遮挡内容的 Close preview 气泡。
同一条消息的可预览图片按附件顺序组成 gallery，支持上一张/下一张、左右方向键
和位置计数；首尾禁用对应按钮，单图隐藏导航，非图片和无 attachment ID 项跳过。
预览仅请求当前图片，切换时独立重置错误/重试状态，不影响消息缩略图。

移动端 composer 的权限按钮限制宽度，完整权限名称保留在菜单和无障碍标签中。运行中 Queue/Steer/Stop 在手机和桌面均直接可见，Steer 以独立按钮放在 Queue 旁，未实现的语音按钮不占用手机工具栏。Project 原生选择保留系统交互，但用自定义箭头和明确的深色背景/边框；RunBadge 内部图标与文字保持同行。移动端顶部栏为 44px 最小高度加安全区，刷新入口移至用户菜单。行内代码与正文一起换行，超长路径可在容器内断行，每行保留独立背景，不再使用 inline-block 形成整块灰底。流式 Markdown 将代码内反斜杠视为字面字符，避免错误补闭合符。

共享 `MarkdownMessage` 在 GFM 之后启用 `remark-cjk-friendly/parseOnly`，使
`这是**（加粗）**文本`、`**说明：**后文` 等中文与标点相邻的粗体正确解析。
流式和最终正文使用同一解析配置，代码块、行内代码及转义星号保留字面内容。
跨设置变更或 subagent 完成通知拼接正文后，原本处于段尾的 `**说明：**` 可能
紧接中文后文；回归测试覆盖历史还原和实时拼接，确保合并不会使粗体消失。

```txt
Cloudflare Access 负责入口身份。
PAX Manager 负责用户、节点、agent、session、message 等资源。
Next.js 本地同源 proxy 负责把浏览器请求安全转发给 PAX Manager。
TanStack Query 管服务端数据。
Zustand 管纯前端 UI 状态。
WebSocket runtime 管 live agent tunnel。
```

## E2EE durable transport

Pairing 生命周期由 `pairing-lifecycle.ts` 和 `use-browser-pairing.ts` 管理。
新增 owner-only `GET /agents/{agent_id}/e2ee/pairings/{pairing_id}` 返回 pending、
approved、expired 或 superseded。前端先尝试取回匹配的已批准密钥包，再解释请求终态，
避免把“已批准但未取回”当成过期。创建明确失败只删除本次本地 pending；响应丢失或
5xx 保留恢复材料，用户可创建新的 request ID，不要求复用旧请求。过期和被替代结束
轮询并允许新建。网络异常进入结果待确认，自动重试以服务器期限（旧记录回退为十分钟）
为界；手动检查、窗口重新获得焦点、重新进入页面仍可取回已批准密钥。保留历史行和本地
恢复材料，不做批量删除或 root key 轮换。Manager 的状态查询和 supersession 改动须
先于 Console 部署。BDD 场景见 `docs/e2ee-pairing-lifecycle.feature`。

Home 在允许开启 E2EE 前检查当前 agent 的浏览器 root key。缺少密钥或读取失败时，
显示说明和带 agentId 的 Pair E2EE 入口；检查中不可开启。切换 agent 保留加密意图，
但未就绪时阻止提交，不降级为普通会话。窗口重新获得焦点时刷新本地密钥可用状态。
React 只保留就绪状态，不保留密钥；创建时仍由 runtime 校验。

新的 encrypted transport 保留 paxd 到 Manager 的可靠 WebSocket，把 PostgreSQL
作为跨实例路由和恢复的 durable truth。Manager 只读取经过 AES-GCM AAD 认证的
最小路由 metadata，不解密 ACP payload：

```txt
Browser --encrypted command/HTTP--> 任意 Manager
        <--encrypted event/SSE---- 任意 Manager
                                      |
                         PostgreSQL command/event + LISTEN/NOTIFY
                                      |
                         持有 agent tunnel 的 Manager
                                      |
                              reliable WebSocket
                                      |
                                    paxd
```

协议实现集中在 `src/features/e2ee/`：

- `envelope.ts` 定义 v1 AES-256-GCM envelope。Root key 为 32 字节，command 和
  event 使用 HKDF-SHA-256 分方向派生；`protocol_version`、`cipher_version`、
  `key_epoch`、`record_id`、`agent_id`、`session_id`、`kind` 作为 AAD。
- `transport.ts` 只发送 opaque command，并用 `Last-Event-ID` 恢复 encrypted
  event SSE；cursor 只在一个 batch 的 frame 全部解密并交给调用方后推进。
  HTTP 结果不确定时必须重发 `prepareEncryptedCommand` 产生的同一个 envelope，
  不能用相同业务 ID 重新加密出不同 nonce/ciphertext。
- `root-key-store.ts` 在浏览器 IndexedDB 中按 agent 保存开发阶段手工共享的
  root key。Settings / Privacy & security / Encrypted chats 里的手动保存和删除入口是开发工具，只对管理员显示；`/e2ee` 实验页同样只给管理员（`AdministratorRoute`），其他人回到 Encrypted chats。key 不经过 Manager API。

paxd 在解密并接受 `session/prompt` 时按 prompt request 建立稳定 `turn_id`，并在
encrypted event plaintext 中以 `{ turn_id, frames }` 返回；canonical encrypted
history 使用同一个 ID。Console 解密后把该 ID 注入所有 live `SessionEvent`，并将
本地 optimistic `pending-turn:*` 重绑定到真实 turn，使实时内容在运行期间接管该轮
agent projection，durable `turn_done` 到达后再由 history 接管，避免两份重复渲染。

浏览器端接口为：

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/encrypted-commands
GET  /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/encrypted-events
```

`agent_sessions.transport` 是 workbench 选择链路的 durable truth，值为
`manager` 或 `e2ee`。第一条 encrypted command 会在同一事务中把对应 session 标成
`e2ee`；Manager 启动时也会根据已有 command、event、canonical encrypted history
回填旧数据。Home 的普通 session rail 同时展示两类会话，E2EE 会话带锁和
`Encrypted` label，点击后仍打开同一个 embedded Session workbench。

Workbench 只能按服务端 session marker 切换，不能因为浏览器恰好保存了某 agent 的
root key 就切换，因为同一个 agent 可以同时拥有普通和 E2EE session。E2EE session
使用 encrypted turn replay、encrypted event SSE 和 encrypted command；浏览器缺 key
时显示 locked notice，绝不能静默回退到 Manager 明文 `/conversation`。当前已支持
history、live frame、prompt、cancel 和加密附件；queue、steer 及 Manager 明文
permission projection 在有对应的 encrypted ACP 语义前保持禁用。`/e2ee` 页面继续
作为诊断入口，不再是访问加密 session 的唯一入口。

Home 新建 composer 提供 `Encrypted` toggle。该值是明确的 session creation
intent，并通过 embedded workbench props 传递，不能靠“浏览器有 key”推断。开启后
按以下顺序执行：

```txt
检查当前 agent root key
  -> 创建 Manager session
  -> encrypted command: session/new
  -> 等待 paxd 的加密 ACP response
  -> Home 接受 session assignment / 保存 Project Target
  -> encrypted command: session/prompt
```

任何 `session/new` 失败都不能提前把 Project Target 当作已成功 native assignment。
关闭 toggle 时仍完整使用原 `/conversation` 创建链路。

## 当前本地开发链路

本地浏览器不要直接访问 `api.paxworkspace.net` 的业务 REST API。这样容易遇到 CORS、Access cookie 等问题。

当前推荐链路是：

```txt
Browser
  -> https://paxworkspace.net
  -> Cloudflare Tunnel
  -> http://localhost:3000
  -> Next.js app
```

REST 请求走同源 proxy：

```txt
Browser
  -> https://paxworkspace.net/api/pax/api/v1/user/self/me
  -> src/app/api/pax/[...path]/route.ts
  -> https://api.paxworkspace.net/api/v1/user/self/me
```

这样浏览器 REST 只面对 `paxworkspace.net`，复杂的 Cloudflare Access identity 转发集中在 Next route handler 里。直接 agent tunnel 则使用 `wss://api.paxworkspace.net`。

双域名迁移期间，浏览器 REST 仍只面对当前 Console 同源入口。生产容器可将 `PAX_MANAGER_URL` 指向内部 `http://pax-manager:9879`，route handler 将入口提供的 `Cf-Access-Jwt-Assertion` 原样交给 Manager 验证，避免把不同 Cloudflare 账号签发的 JWT 再送入另一个账号的 Access 边界。

直接 agent tunnel 根据运行时浏览器 hostname 选择入口：`paxworkspace.net` 使用 `wss://api.paxworkspace.net`，`ws.lakeward.net` 继续使用 `wss://api.lakeward.net`。显式 `NEXT_PUBLIC_PAX_WS_BASE_URL` 仍优先，但它属于 Next.js build-time public env，不适合用一个镜像承载两个不同 hostname。

## 关键环境变量

本地 `.env.local`：

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=https://api.paxworkspace.net
PAX_CF_AUTHORIZATION=<pnpm auth:local 自动写入>
```

含义：

```txt
NEXT_PUBLIC_PAX_API_BASE_URL
  浏览器调用的 API base。默认应该是 /api/pax，不要让浏览器跨域直打 api.paxworkspace.net。

NEXT_PUBLIC_PAX_USER_SCOPE
  当前用 self，让后端按 Cloudflare Access 身份解析当前用户。

NEXT_PUBLIC_PAX_LOGOUT_URL
  顶栏「Sign out」跳转的地址，默认 /cdn-cgi/access/logout（Cloudflare Access
  的同源登出端点，结束 paxworkspace.net 的 Access 会话）。仅当 console 由
  其它入口托管时才需要覆盖。

PAX_MANAGER_URL
  Next server-side proxy 的上游 PAX Manager 地址。

NEXT_PUBLIC_PAX_WS_BASE_URL
  可选的浏览器 agent tunnel origin 覆盖；托管默认值为 wss://api.paxworkspace.net。

PAX_ACCESS_APP_URL
  可选的本地 Cloudflare Access 登录目标。auth:local 依次使用该值、
  PAX_MANAGER_URL、https://api.paxworkspace.net，并把最终计算值作为
  PAX_MANAGER_URL 写回 .env.local，不会硬编码覆盖显式的本地/替代地址。
```

登出链路：顶栏右上角的用户邮箱是一个下拉触发器（`src/components/shell/topbar.tsx`
配合 `src/components/ui/dropdown-menu.tsx`），点击展开后的「Sign out」会把浏览器
导航到 `LOGOUT_URL`（见 `src/features/api/client.ts`）。登出不经过 `/api/pax`
proxy，由 Cloudflare Access 直接处理，组件不感知 Cloudflare 细节。

如果未来需要无浏览器 cookie 的本地调试，可以增加：

```txt
PAX_CF_AUTHORIZATION=<local-only CF_Authorization value>
```

运行 `pnpm dev` 时会先通过 `cloudflared access` 获取本地 Access token
并写入 `.env.local`，再启动 Next.js。也可以单独运行 `pnpm auth:local`
刷新 token。该脚本针对计算出的 API application URL 登录，并把同一个 URL 写入
`PAX_MANAGER_URL`。注意不要提交真实 token。

### 连接本地 pax-manager

如果要让 console 连本地启动的 `pax-manager`，浏览器侧仍然保持同源
`/api/pax`，只改 Next.js server-side proxy 的上游：

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=http://localhost:19879
PAX_CF_AUTHORIZATION=local-dev
```

把 `19879` 换成本地 manager 实际端口。启动 console 时使用：

```bash
PAX_SKIP_AUTH_LOCAL=1 pnpm dev
```

`PAX_SKIP_AUTH_LOCAL=1` 只是不运行 Cloudflare token 自动刷新，避免脚本把
`.env.local` 改回远端 `https://api.paxworkspace.net`；它本身不会提供身份。
`src/app/api/pax/[...path]/route.ts` 仍会检查 `Cf-Access-Jwt-Assertion`、
浏览器 cookie 或 `PAX_CF_AUTHORIZATION`，所以本地模式也要保留一个
`PAX_CF_AUTHORIZATION`。如果本地 manager 仍校验 Cloudflare JWT，就填真实
token；如果本地 manager 开了 dev auth bypass，`local-dev` 占位值即可。

## 目录结构

```txt
src/app/
  Next.js App Router 入口、页面路由、server route handler。

src/app/api/pax/[...path]/route.ts
  本地同源 REST proxy。Cloudflare/CORS 问题优先在这里收敛，不要散落到组件里。

src/components/
  只放 UI 组件和页面组合。组件可以调用 feature hooks，但不要自己拼后端协议细节。

src/components/ui/
  本地 UI primitives。当前包括 Button、Badge、SearchBox、Tooltip、TruncatedText、MonoId、
  EmptyState、InlineError、ErrorNotice、SuccessNotice、SectionTitle、ConfirmDialog、
  DiscreteSlider。
  当前只把 Radix Tooltip/Slot 作为底层能力使用，还没有全面引入 shadcn 生成组件。
  DiscreteSlider 负责固定档位、预览与提交事件；功能阶段的文案和语义由管理员配置模块封装。

src/features/flags/
  用户功能开关 hooks 与 FeatureRoute；布尔结果由 Manager 解析，使用 TanStack Query
  缓存，并支持普通用户预览和旧版 Manager 的 404 兼容。

src/features/runtime-config/
  管理员运行时配置的契约类型、同源区域请求、快照与审计查询。
  /admin/config 的页面组合位于 src/components/admin/config/。

src/components/collaboration/
  Collaboration 工作区页面。teams 和 friends 是独立路由页面
  （/collaboration/teams、/collaboration/friends），teams 页内部按
  team-list-panel / team-detail /
  team-members-section / team-agents-section / team-audit-section 拆分；
  envelopes、knowledge 各自单文件，共享 ui 下的 EmptyState / InlineError /
  SectionTitle。mutation 后的缓存失效统一走 src/features/api/invalidation.ts
  的 useTeamInvalidation / useFriendInvalidation。

src/components/home/
  Home 工作台。左侧是统一的 Project / Session 树：Project 下嵌套其
  primary sessions，未绑定 Project 的 session 放在 Recents；session 仍支持
  在同一个 filter control 中多选 agent、node，并选择 Include archived；
  长选项在弹层宽度内截断显示，完整内容通过 tooltip 保留。
  默认列表不展示 archived session；Session 行可通过现有 PATCH 接口归档或恢复。
  正常选择 session
  会保持 Home 挂载并通过 `/?session_id=...` 在右侧打开 embedded workbench；
  地址栏直接进入时也兼容旧的 `/?sessionId=...`，初始化后会规范化为
  `session_id`，再解析 session 对应的 node/agent 并加载 history；
  包括 Command/Ctrl 点击在内的 Home session 链接都使用同一 URL。Project 创建、改名、调整父级、归档以及 Target CRUD 都位于
  Settings / Projects；Home 只负责选中 Project 和开始工作。Target 绑定 Agent
  和 cwd intent，支持同一
  Project/Agent 下多个不同 cwd、编辑、启用/禁用和唯一 enabled default。
  Home composer 不直接暴露 Target，而是让用户选择可选 Project、Agent 并输入
  Workspace 路径。没有自动匹配或手动选择的 Workspace 时，新会话使用 `/tmp`，
  并保留已选的 Project。若已有相同 Project/Agent/cwd 的 enabled Target，则复用并在
  Conversation 请求中携带 `project_target_id`；否则请求只携带
  `primary_project_id` 和 cwd，只有用户勾选 Save as workspace target，才在 native session 分配成功后创建 Target。
  后端先创建 native ACP session，成功后才把 Agent、cwd 和
  `primary_project_id` 固化到 PAX Session。
  `primary_project_id` 只表达单一的主要
  启动上下文；未来 secretary agent 给一个 Session 标多个 Project 应使用独立
  多对多 label/association，不复用这个字段。admin 可在右上角用户菜单启用
  `Preview as user`，隐藏管理员工具并让功能开关按普通用户计算，以检查公开版本。
  该模式属于 Zustand 客户端 UI 状态。
  Collaboration 的桌面、移动导航都由 `useFeature("collaboration")` 控制；
  Manager 的阶段和试用名单决定普通用户能否看到该入口。
  底部 composer 保持 clean session 默认入口，并提供 agent 选择、附件入口和
  tool-call approval 偏好；重名 agent 在 agent selector 中显示为
  `agent @ node`。nodes / agents 的详细列表仍放在 Settings 组的子页里，
  sessions 不再是 sidebar 一级工作区。
  当用户还没有 node 或 agent 时，Home 会展示 node registration 和 Devices
  的 onboarding 入口。移动端 Workspace 输入独占一行，避免被 agent 和审批控件挤压。
  左侧 Session rail 在窗口重新聚焦时立即刷新，并在页面可见期间每 15 秒低频轮询；
  Session 分配和 runtime 完成也会失效 user-scoped session list，使状态、预览、时间和
  排序不会停留在首次加载结果。列表使用独立的 `session-list` query namespace，不能
  用 session resource 的 `sessions` 前缀，避免误刷新 history cursor 并重启 `/events`
  observer。
  手机端在全局 Topbar 下方提供独立的 Session tabs 行，与 Session tools header 和
  composer 分层。点击 tab 直接切换，关闭 tab 提供 Undo，但不会 archive/delete
  Session，也不会 stop/cancel 后台 agent。工作集按用户只在 localStorage 保存有序
  session_id，标题和 run status 仍来自 TanStack Query；同一时间只挂载当前
  SessionWorkbench。Session tools header 在手机端默认折叠为只显示 Session 名称、
  加密状态和运行状态的紧凑行；点击后展开原有 Node / Agent、重命名、runtime actions
  和 side panel 入口，再点击向上箭头收回。该行为由共用 SessionWorkbench 承载，
  因而 Home 内嵌和独立 Session 路由保持一致，桌面端仍始终显示完整 header。
  手机全局 Topbar 同时提供等价于浏览器刷新按钮的 hard reload。
  Android 预览包使用 package id `net.paxtech.console` 的 Bubblewrap TWA；网页 manifest
  位于 `public/manifest.webmanifest`，签名证书指纹位于
  `public/.well-known/assetlinks.json`。两者随现有 `https://paxworkspace.net` 的正常
  Console 发布上线，不需要第二套部署。Cloudflare Access 必须允许匿名读取
  `/.well-known/assetlinks.json`，Android 才能验证域名并隐藏 Custom Tab 地址栏。

src/components/home/project-rail.tsx
  Project 层级导航和 Project CRUD。服务端 hierarchy 是真相；前端仅构树、排序，
  并在编辑父级时排除自身和 descendants。

src/components/resources/
  Settings 下的资源页。My devices 聚合 Nodes / Agents；Privacy & security 收纳 Encrypted chats 与
  active approval grants（Allowed actions），Advanced settings 收纳 API keys 和手动注册 token（pending approvals 留在 Home Inbox）。
  Service status 公开服务、设备与 Agent 各自的状态。Inquiries 和 Conversations 属于 Home action/deep-link，
  不再伪装成系统设置。旧资源列表 URL 保留 redirect。

src/components/artifacts/
  timeline publication 与 Session Artifacts 侧栏共用的权限安全 document
  viewer。Source adapter 先把 publication / session artifact 归一为
  ArtifactDocument，builtin renderer registry 再按后端 preview_kind、
  content_type、filename 后缀依次解析 image / pdf / html / markdown / text /
  json / jsonl / csv / download。宿主 shell 统一负责 Preview、Download、
  Open page、Open file、fullscreen 和状态；文本 renderer 有 byte / line /
  record / table 预览预算，HTML 只在 sandbox iframe 中展示。侧栏和 timeline
  保留紧凑预览，同时链接到受 AuthGate 保护的全宽独立页
  /artifacts/publications/[publicationId] 与 /artifacts/files/[artifactId]；
  独立页复用同一 renderer，并自动取得短效 preview URL。
  两处 Download 入口均通过原生 `download` 和 `target="_self"` 访问同源
  content API，避免新窗口导航触发 Android App 链接接管；保留 noreferrer、
  attachment disposition 与签名存储重定向。Worker 来源校验和 Manager
  文件归属校验继续生效。Android Chrome 与已安装 TWA 均需验证下载。
  内嵌 viewer 默认只显示紧凑文件行；Collapse 隐藏已挂载内容，保留阅读位置和
  图片缩放；Close 使在途请求失效并释放 object URL，保留可重新 Preview 的文件行。
  Zustand artifact-preview-store 只保存 [user_id, session_id] 范围内当前展开的
  viewer instance，协调 timeline 与侧栏同一时间只展开一份预览，不保存内容或 URL。
  Fullscreen 使用 Radix dialog；Esc 退出全屏，内嵌预览内的 Esc 关闭该预览。
  图片支持完整适应、原尺寸缩放、像素尺寸和解码失败重试；沿用通用 download
  元数据的 MIME/文件名 fallback、blob 预览预算和 HTML sandbox 隔离。

src/components/sessions/
  Session workbench。把 REST 历史消息和 WebSocket live events 合成时间线。
  Header 支持通过 node/agent-scoped session PATCH 内联修改名称。Manager 返回的
  `name` 是最终显示名，`reported_name` 是 paxd 最近上报的原始名称，
  `name_is_custom` 表示用户覆盖是否生效。周期性 session report 不覆盖自定义名称；
  用户选择恢复时发送 `{ "use_reported_name": true }`。成功后同时更新 session
  metadata，并失效 agent session collection 与 user-scoped `session-list`。

  daemon agent connection 的 `report_local_sessions` 默认关闭，可在连接编辑表单中
  明确开启。关闭时 paxd 不上报仅从本地日志扫描出的 session，但仍会上报存在于本机
  ACP route 表中的 manager/Console 创建 session，保证这些 session 的发现和名称同步
  不受影响。

  当同一台 paxd 上有多个 remote identity 指向同一个规范化 Cloud API URL 时，paxd
  会强制采用上述仅 ACP route 上报模式，即使连接配置中的开关仍为开启。原因是共享
  paxl 数据不包含云端账号归属，不能安全地把扫描结果分配给任一账号。

  Session observer 的 `/events` SSE 在浏览器网络错误、无 terminal event 的提前
  断流、以及 408/429/502/503/504 时自动重连。重连保留 history cursor 和当前
  timeline buffer，采用最大 5 秒的指数退避；鉴权错误、非瞬时 API 错误、组件卸载
  或切换 session 时停止重试。

  公开用户的 Session 右侧上下文面板提供 Tool evidence 和只读 Artifacts；
  Artifacts 支持列表、刷新、signed URL 预览和下载，不提供旧的浏览器上传入口。
  Knowledge capsules/injections 由 `useFeature("knowledge_capsules")` 控制。
  其余尚未迁移的管理员实验入口继续受有效管理员视图控制。

  连续的 thought/progress 与 tool call 从第 1 个事件起按原顺序聚合为默认折叠的
  活动行。明确的最新流式思考显示 Thinking…（中文为“深度思考中”，与展开后的
  思考详情一致）；可识别的运行工具显示 Reading files…
  等动作，未知工具显示 Using tools…，并行工具显示数量，排队不冒充执行。
  没有活跃工具和最新流式思考时显示 Working…，不推断正在思考或重试。
  仅当前会话模型配置明确为 DeepSeek 时在思考标签前展示 20px 鲸鱼娘头像；
  读取所选模型 ID/名称，现代配置优先于旧模型配置，不扫描未选候选、权限模式或
  会话旧模型元数据。未知模型隐藏头像，模型确认切换后通过 timeline prop 和 memo
  比较同步现有行；其他模型保留普通活动图标、思考文案和耗时。
  头像始终保持正向；仅当前活跃思考在 20px 图片外显示独立的 24px 加载环，
  仅环每秒旋转一圈，与标签共用 `isLiveThoughtActivity` 判断。
  工具、审批、历史和完成态移除加载环，图片及外层容器均不旋转。
  遵循减少动态偏好，透明资源经 Next Image 按显示尺寸优化；
  [资源来源与生成提示词](whale-chan-thinking-asset.md)保留在仓内。
  思考结束后显示“已深度思考1s”，按可用的起止事件时间保留最多一位小数；
  下一工具或审批即截停计时，不计入工具执行和审批等待。仅纯思考组可用组结束时间，
  混合组末段、旧聚合格式及缺少有效边界时仅显示“已深度思考”。纯思考完成组同步
  使用完成文案，DeepSeek 保留静态头像，含工具的完成组保持工作时长标签。
  执行中的消息尾部若没有活跃活动行，则保留呼吸灯/三点等待动画；不能因本轮曾有
  输出就永久隐藏。已有活动行动画时不重复展示，结束、取消、失败或待授权时收起。
  原始工具名称与内容保留在展开详情中。工具行仅在展开时选择 Tool 证据面板；
  点击时读取原生 `details.open`，折叠（包括自动展开的待审批工具）不得重新弹出
  已关闭的证据面板，保留原生鼠标、触摸和 Enter/Space 行为。活动段结束后显示轻量的 `› Worked for 18s`，
  无有效结束边界时仅显示 `Worked`，不再统计操作数量或显示完成勾号。单个工具也使用同一活动行；活动段
  展开后直接显示各项思考和工具记录，去掉中间的 Tool calls 分组。
  工具失败只保留在操作详情，由 agent 处理，不提供用户重试按钮、不改变 session
  runtime status，也不由前端自动重跑工具。待授权请求在折叠行外始终可操作，
  段内不重复显示同一待授权控件。原有授权范围、提交锁、diff 和 Tool evidence 保留。
  completedAt 仅由结束当前活动段的消息或 turn_done 时间生成，属于视图投影元数据，
  不写回后端。投影时保留已完成 turn ID；迟到的 progress/tool 结果追加到原轮次最后的
  已完成活动段，不修改当前 active turn 的归属，也不关闭新轮次的运行活动。原活动段
  不在当前历史中时，使用无虚构时长的已完成 Worked 段保留结果。无 turn ID 的旧事件
  在下一条用户 prompt 处重新开始分组。时间线 block 使用 8px
  间距；agent 与 user 正文使用 14px 字号、20px 行高，Markdown H1/H2/H3
  分别使用 18px/16px/15px 字号，引用使用 13px 字号；Session 与 Home composer
  桌面输入框和正文一致，使用 14px 字号、20px 行高。小于 640px 的手机布局中，输入和 agent/user 正文统一使用 16px/24px，
  表单控件至少 16px，避免聚焦放大并保留手动缩放；较宽布局不再因带触屏而统一放大。
  Command 建议列表只允许纵向滚动，长名称、描述和提示在 composer 宽度内换行。
  Markdown 段落间距为 6px。
  agent message 和 work group 不再额外增加纵向 padding，因此文字紧接工作过程时
  仍保持 8px block 间距。

  `pax:invocation` 是 PAX 为 agent-to-agent 调用生成的展示替身消息。
  `pax:invocation_pending` 是同一展示模型的中间态，会先渲染到 timeline；
  后续最终态 `pax:invocation` 通过 `raw_json.replaces_message_ids` 指向 pending
  message id 时，会在 history projection 和 live merge 中替换掉 pending 卡片。
  history 进入时间线前会先按 display contract 投影：把 invocation 渲染在
  `parent_message_id` 的位置，隐藏 `raw_json.replaces_message_ids` 指向的真实
  transcript 消息；如果没有 replaces 列表，则隐藏 parent。live `session/update`
  里新增的 `message_type = "pax:invocation"` / `pax:invocation_pending` frame
  也会归一成同一种 timeline event，并在 merge 阶段替换已经显示过的 parent
  或 pending event。

  `pax:artifact` 是 Agent publish_artifact 成功接收后的展示替身消息。
  timeline 以 durable history 为准恢复 publication 卡片；如果 live frame 也带着
  同一条 `pax:artifact`，merge 会按同一个 message/part id 去重。卡片内部轮询
  publication state，`queued/uploading` 显示 spinner，`available` 再请求
  `/content/main` 获取 preview/download。

src/components/shell/
  Console 外壳：sidebar、topbar、主布局。

src/components/providers/
  全局 providers，比如 TanStack Query。

src/features/api/
  REST API client、resources hooks、query keys、types。

src/features/auth/
  当前用户认证 gate。进入 Console 前先请求 /me。

src/features/runtime/
  Agent tunnel runtime、WebSocket 状态、事件归一化。

src/stores/
  Zustand store，只放纯 UI 状态。
```

UI 约定：

```txt
长 ID / endpoint / file path / API key prefix
  使用 TruncatedText 或 MonoId，hover tooltip 展示完整值。
  卡片中的 node/agent/session id 可用 src/lib/format.ts 的 compactId 缩短显示，完整值放 tooltip。

status / count pill
  使用 Badge 表示需要扫读或行动的状态，例如 connected / running / failed / approval required / revoked / offline。
  普通 metadata、数量、路径、endpoint、resource type 优先用 muted text 或 MonoId，不要都做成 pill。

按钮和搜索框
  优先使用 src/components/ui 下的 Button 和 SearchBox，避免每个页面重新手写尺寸。
  图标 toggle 需要在手机点按后也显示说明时，使用 Button 的 tooltipOnClick；
  同时保留 aria-label 描述动作、aria-pressed 描述状态。
  Button 使用 asChild 且同时带 icon 时，由 primitive 内部的 Radix Slottable
  标记真正承接 props 的单个 React element；调用方仍需提供一个元素（例如 a）作为 child。

整体界面风格
  走 Codex-like dark workbench，而不是通用 dashboard。
  优先使用 split panes、compact rows、timeline、evidence panel。
  避免大 hero、KPI-card grid、每个 section 都套 rounded card。
  签名 accent 色为 --accent #b8b8b8（小字/图标用更亮的 --accent-bright #d2d2d2），
  只用于小面积交互信号：选中态底色（bg-accent/10，hover 加深到 /15；
  segmented tab 用 bg-accent/15 + accent-bright 文字）、左侧指示条、
  聚焦环/光晕、hover 强调；
  不要把 accent 或渐变用作大面积品牌装饰。body 使用纯色中性雾面炭灰 #262626，
  正文使用柔和灰白，::selection 使用中性灰 accent 色。
  Cards 只用于可选择实体、modal、独立工具或确实需要框住的复杂内容。

Sidebar 折叠
  使用 Zustand 的 sidebarCollapsed，不要放进 URL 或服务端数据。
  ConsoleLayout 使用 flex；Sidebar 自己用 width: 248/76px 控制展开/收起，并带 overflow-hidden。
  Console shell 固定在动态视口内并持有页面级 overflow；内部 pane 必须用 flex
  可用高度，不要再用 100vh 或 min-h-screen 撑开根页面，滚动只留在对应 pane 内。
  手机宽度隐藏 Sidebar，保留 Topbar；Home 默认显示 clean composer，并用左侧抽屉承载 Project / Session rail。
  Sidebar 自身使用安静的 surface 和 compact nav rows，不保留固定的 Current node 区块。
  Sidebar 一级入口保持粗粒度：顶部只有 Home 和 Collaboration；
  Settings 作为侧栏底部的独立入口；进入后用 272px 设置侧栏替换普通工作区导航，
  通过 Back to workspace 返回。工作区原有折叠状态保留，设置侧栏不受它影响。
  Settings 按 Devices & agents、Work、Privacy & security、General、Advanced settings、
  Administrator 分组。窄屏从总览进入各入口并逐页返回，不增加第二层横向导航。
  Collaboration 展开时在 Sidebar 二级导航承载 Teams、Friends、Envelopes、Knowledge。
  Team invites 属于 Teams 页面里的 team action queue，不作为 Collaboration 并列二级入口。
  不要把这些全局二级 tabs 放进具体页面 header 或页面组件内部。
  不要用动态 Tailwind grid-cols-[...] 字符串控制主布局列宽，容易被 dev cache / class 扫描影响。
```

## 服务端数据和 UI 状态边界

TanStack Query 管这些：

```txt
current user
resolved feature flags
regional runtime configuration / audit records
nodes
agents
sessions
messages
mailbox history
teams
team members / invites / agents
friends
envelopes
knowledge capsules / injections
metrics
pagination
refetch
invalidation
```

Zustand 管这些：

```txt
activeNodeId
activeAgentId
activeSessionId
sidebarCollapsed
drawer open/close
composer drafts
local filters
临时 UI selection
兼容保留的旧 open-session 本地 id（不再展示横向 tabs）
```

旧 tab id 仅为本地 UI 数据，移除 tabs 展示不删除或停止 session。Recent 列表的
标题、状态仍从 TanStack Query 的 user session list 派生。

不要把 nodes、agents、sessions、messages 复制进 Zustand。否则会出现两个 truth source。
同理，teams、friends、envelopes、knowledge capsules/injections、session artifacts
也属于服务端数据，只通过 TanStack Query 缓存和失效刷新。

## 协作与知识资源

Console 现在把 pax-manager 的协作和知识交接能力放在 Collaboration 一级入口下：

```txt
Teams
  /collaboration/teams 独立页面：team 列表、成员、team invites、team agents 和 audit。
  Team invite 前端必须显式提交 member/operator，不依赖后端默认 role。

Friends
  /collaboration/friends 独立页面：friends 的创建、接受、alias、remove、block。

Envelopes
  类邮箱的收发箱。Envelope 当前承载 knowledge_capsule payload。
  创建 envelope 前需要 accepted friend；accept 后后端会 unpack 成 knowledge capsule。

Knowledge
  knowledge capsules 列表、详情和 archive。
  Session workbench 可从当前 session 创建 capsule，也可把 capsule 注入当前 session。
  注入通过 /sessions/{session_id}/knowledge-injections 创建 system_handoff 消息，
  UI 仍然通过 REST history 和 runtime events 渲染时间线。

Attachments
  Session composer 通过 /attachments 创建用户附件，浏览器按返回的
  upload.protocol 分派上传：s3_presigned_put 对 ticket URL 直接 PUT 文件并原样
  携带 ticket headers；write-once PUT 返回 412 时视为可能已落盘并继续 complete，
  由 manager 的 HEAD 校验决定最终是否接受，其他非 2xx 仍失败；gcs_resumable 保留
  旧的 initialize + session URL PUT 流程；未知协议在发请求前报错。成功后再调用
  /attachments/{attachment_id}/complete 把状态变成 completed。真正发 prompt 时，
  前端把 attachment_id 放进 /conversation 的 content block；附件本身不绑定 agent。

Local file links（本地文件链接）
  agent 输出里指向其本机的路径（markdown 本地 href、工具输入的绝对路径、diff
  文件头）统一渲染为 src/components/ui/local-file-link.tsx 的 LocalFileLink：
  tooltip 为真实路径，复制按钮只写入不含 file:// 和行号后缀的绝对路径，复制在任何
  场景都可用。解析在 src/features/local-files/local-file-href.ts。
  SessionWorkbench 挂载 LocalFileFetchProvider（LocalFileLinkContext）；E2EE、
  node/agent 离线或尚未创建的 session 下 enabled=false，artifact viewer 与独立页
  没有 provider，只能复制。启用时点击链接：
  GET /sessions/{session_id}/artifact-fetches/check?path= 预检并展示完整路径确认，
  POST /sessions/{session_id}/artifact-fetches {path}：accepted=true 返回
  ArtifactPublication（origin=user_fetch），复用 useArtifactPublication 轮询并在
  对话框内嵌 PublicationArtifactViewer；accepted=false 返回 denial{code,rule,message}。
  503 表示 node 离线，409 表示 E2EE。会话内"已获取"记录是纯客户端 UI 状态，放在
  Zustand（useLocalFileFetchStore），publication 数据仍归 TanStack Query。
  行为场景见 docs/local-file-links.md。

  Complete standalone `visualize` references also become LocalFileLink nodes
  through `remark-local-file-references.ts`. The Markdown transform consumes a valid
  local `path` only after the closing U+E201 arrives; the optional `mode` does
  not change the existing fetch dialog. Streaming fragments and code examples
  remain literal text. Rendering never starts a fetch or adds history messages.
  Complete `:codex-file-citation{path="..." ...}` directives use the same file-link
  flow, both standalone and inline. Only the local path determines the target;
  artifact kind, purpose, sheet/range, and page fields do not execute any action.
  Incomplete/malformed directives, code examples, escaped text, and link labels
  remain literal; existing Markdown formatting is preserved.

Artifact publications
  Session timeline 识别 `message_type = "pax:artifact"`，从
  `parts[*].payload_json.publication_id` 或
  `artifact-publication://{publication_id}/main` 里恢复 publication id，随后轮询
  /artifact-publications/{publication_id}，并用
  /artifact-publications/{publication_id}/content/main 获取安全预览或下载地址。
  前端以 publication id 作为卡片 key，不按 artifact id 去重。publication 卡片
  和旧 Session artifact 工具都进入 src/components/artifacts 下的共享
  ArtifactViewerShell；两种 source 只负责取得各自的受控短效 URL。卡片和侧栏
  的 Open page 分别进入 /artifacts/publications/{publication_id}?ref=... 与
  /artifacts/files/{artifact_id}?ref=...，独立页不会产生公开 artifact URL。

Artifacts
  Session Artifacts 面板对所有 session 用户开放只读能力。
  SessionArtifactsPanel 管理列表与预览的本地导航：点击条目后原位切换到
  自动加载的共享 viewer，返回列表时恢复滚动位置和焦点，不在长列表底部
  堆叠预览。资源面板标题、标签和关闭按钮固定，内容区域独立滚动。列表走
  /sessions/{session_id}/artifacts，预览/下载走 artifact content endpoint 返回的
  signed GET URL 或 redirect。普通文件预览由共享 builtin document renderer
  registry 解析；Markdown/text/JSON/JSONL/CSV 只拉取有预算的只读预览，
  image/PDF/HTML 在大小预算内读取 signed URL，再用本地 blob URL 展示。
  后端 download 提示不覆盖已识别的本地 renderer；HTML blob 使用 text/html，
  iframe 只允许 allow-scripts，不允许 allow-same-origin，保持源隔离。Console 不再
  展示旧的浏览器 artifact 上传入口。
```

这些 API 仍然走浏览器同源 `/api/pax` proxy；不要从组件直连
`https://api.paxworkspace.net`。

## 当前 REST 数据流

Home 工作台：

```txt
AuthGate
  -> useCurrentUser()
  -> GET /api/v1/user/self/me
  -> FleetOverview
  -> useNodes(user.user_id)
  -> listAgents(user.user_id)
  -> listUserSessions(user.user_id, page_size=20, page_num=1, optional comma-separated agent_id/node_id)
  -> scroll left rail to fetch the next session page
  -> support agent and node filtering, render embedded SessionWorkbench when selected
  -> on mobile, default to the clean composer and open Project/Session rail as a left drawer
  -> useApprovals(user.user_id)
  -> useEnvelopes(user.user_id, direction=received, status=pending)
  -> useTeamInvites(user.user_id)
```

Sessions redirect fallback：

```txt
AuthGate
  -> useCurrentUser()
  -> useNodes(user.user_id)
  -> listAgents(user.user_id)
  -> Home 通过 GET /api/v1/user/{user_id}/sessions 分页解析 session row
  -> 根据返回的 node_id / agent_id 关联 node/agent label
```

`GET /api/v1/user/{user_id}/sessions` 是 owner 级扁平 sessions list，支持
`page_size` / `page_num` pagination；`agent_id` 和 `node_id` 都可以传
comma-separated 多 id。Home 默认只请求 20 条，滚动左侧 Sessions rail 时再加载
下一页，避免一次性渲染 900+ sessions。
session 排序以 `last_user_message_at`（最近一次被接受的用户 prompt）为准；
assistant streaming、thought 和 tool activity 不得改变列表相对顺序。旧数据依次
fallback 到 `last_message_at` 和 `updated_at`。

Session workbench 的 durable history 使用只依赖 manager session id 的入口：

```txt
GET /api/v1/user/{user_id}/sessions/{session_id}/history
```

PAX Manager 根据当前 principal 和 session row 解析真实 agent，再复用 agent-scoped
storage 查询。前端不能用当前选中的 agent 推断 history owner；旧的带 agent_id
history 路由只用于后端兼容。

现在 active node / active agent 暂时取第一个可用项。等 UI 有 selector 后，再把 selection 接到 Zustand。

## Home 新会话工作位置

已有 Session 的 workspace 路径直接在标题栏显示一次，可选择文字，不提供复制按钮或
重复的只读说明；消息复制保留。创建页顶部只有 Project / Agent、Workspace 两行。
输入框保留内容添加、统一 Session settings、发送；运行中保留 Queue / Stop 和 Steer。
Settings 收纳动态 Model、Fast mode、reasoning 等全部 Agent 配置与 Permissions，
权限升级确认、加载状态、错误状态不变。新建时还可切换加密；Agent 未报告的配置不伪造。
E2EE 不暴露 Manager 配置接口。输入仍由 SessionDraftInput 独立逐字订阅。

Workspace 选择器分 Saved workspaces 和 Enter a path。后者点击 Use this path 才应用，
Save as workspace target 默认不勾选。只有显式勾选且 native session 分配成功后才保存。
已有启用的 Project/Agent/cwd 匹配项复用；优先默认项或唯一项，多个无默认则等待选择。
路径与保存意图按 Project/Agent 隔离，切换后不沿用另一组合的数据；不隐式切换 Agent。
绑定加载期间禁止创建项目会话。

左侧统一 Recent 列表按 Today / Yesterday / Previous 7 days / Earlier 分组，每行带
Project / Agent 上下文。Project 筛选只影响列表，不改变新建上下文。固定顶部控制，
仅列表滚动，移除重复的横向 session tabs。导航仍是 Home 内的 `?session_id=`。
Project 筛选按 session 的 `primary_project_id` 传入后端分页查询，并纳入 Query key，
不能只筛已加载的 20 条。未关联 project 的会话保留在 All projects，归档、Agent 和
Node 条件继续叠加。保留滚动加载，并提供 Load more sessions 作为无滚动条时的入口。
切换筛选保留已打开 workbench 的身份和实例；标题及 workspace 共用左右留白，
手机 20px、桌面 24px，左侧列表文字从边缘内缩 24px。
底部 Home / Collaboration / Settings 保留既有权限规则。

## 当前 Shell / UI 状态

Console shell：

```txt
ConsoleLayout
  flex 主布局
  固定在动态视口内，页面根节点不滚动
  Sidebar 独立控制宽度
  content area flex-1 min-w-0

Sidebar
  expanded width: 248px
  collapsed width: 76px
  collapsed state: useConsoleStore().sidebarCollapsed
  collapsed 时只展示图标，文字通过 Tooltip 访问

Topbar
  使用 Button / SearchBox / TruncatedText，避免按钮和搜索框过宽。
```

本地通过 `paxworkspace.net` 走 Cloudflare tunnel 时，浏览器或 Cloudflare 可能缓存 `/_next/static/chunks/*`。`next.config.ts` 对 `/_next/:path*` 设置了：

```txt
Cache-Control: no-store, max-age=0
```

这只影响开发期静态 chunk 缓存，不改变 PAX API 的数据缓存策略。

## Cloud Run 部署

生产部署推荐使用 Cloud Run 承载 Dockerized Next.js 服务，Cloudflare 继续负责
`paxworkspace.net` 的 DNS、HTTPS、Access 和入口防护。

当前根目录 `Dockerfile` 使用 Next.js standalone output：

```txt
next.config.ts output: "standalone"
pnpm build
node .next/standalone/server.js
PORT=8080
```

Cloud Run 环境变量应保持：

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=https://api.paxworkspace.net
```

生产环境不要固定设置 `PAX_CF_AUTHORIZATION`。浏览器应先经过 Cloudflare
Access 访问 `paxworkspace.net`，Next route handler 再读取请求中的
`CF_Authorization` cookie 并转发给 PAX Manager。
直接 agent tunnel 使用 `wss://api.paxworkspace.net`，依赖浏览器对 API hostname
有效的 Cloudflare Access session；如需替代 origin，使用
`NEXT_PUBLIC_PAX_WS_BASE_URL` 显式覆盖。

## 当前可交互路由

Sidebar 一级入口是粗粒度工作区（顶部 Home / Collaboration，底部 Settings）。
用户任务使用稳定 canonical route，历史平铺 URL 只负责 redirect：

```txt
/                              Home: Sessions + Inbox
/sessions/new                  New session workbench
/sessions/[sessionId]          Canonical session workbench
/artifacts/publications/[id]       Full-width publication preview; ?ref=main
/artifacts/files/[id]              Full-width session artifact preview; ?ref=main
/inquiries                     Home deep-link / agent inquiry composer
/conversations                 Home deep-link / conversation index
/conversations/[id]            Conversation detail
/collaboration/teams           Teams
/collaboration/friends         Friends
/collaboration/envelopes       Envelopes
/collaboration/knowledge       Knowledge capsules
/admin/config                  Runtime configuration (administrators)
/settings                      Settings 总览（桌面与手机同一份目录）
/settings/devices              My devices：每台设备及其上的智能体（单页）
/settings/devices/add          Quick connect / Browser sign-in
/settings/devices/agents/add   Agent setup; optional nodeId selects a computer
/settings/projects             Project hierarchy and launch Targets
/settings/language             Interface language and account region
/settings/service-status       PAX health, devices and agents independently（入口仅管理员可见）
/settings/advanced             Advanced settings 目录（API keys、Manual device registration）
/settings/advanced/permissions Active approval grants
/settings/advanced/encryption  Browser keys and encrypted-device pairing
/settings/advanced/api-keys    API key management
/settings/advanced/node-registration Manual registration tokens
/nodes/[id]                    设备运行信息（仅管理员；其他人回到 My devices）
/agents/[id]?nodeId=...        智能体运行信息（仅管理员；其他人回到 My devices）
```

Legacy `/nodes`、`/agents`、`/approvals`、`/monitor`、`/teams`、`/friends`、
`/envelopes`、`/knowledge`、`/settings/api-keys`、`/settings/node-registration`
都 redirect 到上面的 canonical route；这一层兼容不需要后端参与。

`/settings/api-keys` 已接 `GET/POST/DELETE /api-keys`。新建 key 后只在当前页面展示一次 secret。

`/settings/node-registration` 已接：

```txt
POST /api/v1/user/{user_id}/node-registration-tokens
```

创建成功后只在当前页面展示一次 registration token。

`/nodes/[id]` 和 `/agents/[id]?nodeId=...` 已接：

```txt
GET /api/v1/user/{user_id}/nodes/{node_id}
GET /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}
```

`/nodes/[id]` 也提供 paxd agent control 验证面板，接入：

```txt
GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/status
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/restart
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/upgrade
GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/harnesses
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/harnesses/discover
GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections
PATCH  /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}/stop
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}/restart
DELETE /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}
GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/commands/{command_id}
GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/secret-channel/open
POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/secret-channel/push
```

`/nodes/[id]` 还提供一个独立的"发送密码/密钥到这个节点"面板
（`NodeSecretChannelPush`，不依赖 `features/e2ee` 的 pairing/session
状态）：浏览器调用 `secret-channel/open` 换取 paxd 现场生成的一次性公钥，用
`features/secret-push/crypto.ts` 里的 WebCrypto（ECDH P-256 + HKDF-SHA256 +
AES-256-GCM，与 `paxd/internal/secretchannel/crypto.go` 字节级兼容）在本地加密一
次，再把密文通过 `secret-channel/push` 转发给 paxd；pax-manager 全程只转发不透
明字节，不解密、不落库。每次点击只 open/push 一次；expired 也可能表示节点重启后
丢失了通道记录，因此不自动重开或重新投递，而是提示用户检查节点后手动重试。
输入在开始发送时清空，发送使用直接 async handler，不把明文或捕获明文的函数放入
TanStack Mutation 缓存。

Settings / Devices / Nodes 的每个 node 行（`NodeListRow`）展示在线状态、平台、paxd
版本和 `metadata.paxl` 观测；离线行附带距最后一次 heartbeat 的时长。维护操作都在行
末的操作菜单里：升级 paxd、重启 paxd、升级 paxl、删除设备。Restart 固定发送
`mode: immediate`；打开 Upgrade 弹窗后，前端按 node 上报的 `os/arch` 调用
`GET /api/v1/public/paxd/download` 解析该平台最新的 stable artifact，展示并提交其精确
版本；当前版本相同时禁止重复升级。Upgrade 固定使用 `tag: stable` 和
`mode: immediate`。

三个维护弹窗共用 `DaemonCommandDialog`：确认、提交后不关闭，轮询
`GET .../daemon/commands/{command_id}` 直到命令结束。paxl 的步骤对应 paxd 上报的
`downloading`、`activating`、`verifying`；paxd 重启和升级在 paxd 本地会一直停在
`received`，步骤以 Manager 基于 heartbeat 的 `maintenance_confirmation` 为准。paxd
暂时不可达时（Manager 返回 `stale: true`，旧版 Manager 返回 503）显示为等待重连，
不算失败。关闭弹窗不会取消命令。失败后的 Retry 使用新的 `command_id`，复用旧 ID
只会拿到 paxd 已存的失败结果。

Manager 会记录这些命令，并在每个 node 上返回每种类型最近一条的
`latest_daemon_commands`。列表行展示进行中的命令，或尚未被已安装版本覆盖的最近一次
失败，点击即可打开对应弹窗。有命令进行中时 `useNodes` 每 3 秒刷新。状态折叠逻辑在
`src/features/devices/daemon-commands.ts`，与 Manager 的 `NodeDaemonCommandState`
保持一致，响应里有 Manager 的 `state` 时以它为准。浏览器不再自行保存 command id。

control tunnel 同一时刻只允许一组 query request/response，因此面板按
status → harnesses → agent connections 串行加载。mutation 收到 ACK 后保存
`command_id`，然后每秒查询 agent connections；generation、restart nonce 和
runtime phase 收敛后停止轮询并刷新 agent 列表。command 的 `received` 只表示
paxd 已接收请求，不作为运行完成状态。
connection 查询包含 disabled 条目，也可能返回软删除历史。列表与计数过滤
`desired_state: deleted`，删除收敛接受记录消失或进入 deleted 状态，不再等待
历史行物理删除；旧 runtime phase 不能覆盖删除状态。正常 stopped/disabled 连接
仍保留在列表中。

Manager 以 paxd 上报的连接为准：连接被移除后，绑定的云端 agent 也会被删除，移除确认框
会说明这一点（未绑定 agent 的连接则说明 PAX 中没有对应记录）。Agent 详情页通过
`onAgentRemoved` 在移除收敛后回到 My devices。反过来，删除 agent 时由 Manager 通知
paxd 移除对应连接，设备离线时在它重新连上后补做。

agent connection 创建和编辑支持 `desired_slots`（范围 1–16），新建默认值为
`2`；connection 列表展示的是期望 slot 数，不代表当前已 running 的 slot 数。
Agent 详情页也复用 `NodeDaemonControl`，按 `cloud_agent_id` 精确筛选当前 agent，
通过 Agent runtime settings → Edit settings 编辑 Slots 和运行配置。两处共用
节点 query cache、PATCH 接口及运行状态收敛逻辑；Agent 入口不展示节点级发现、
新建或 harness inventory。无匹配连接时明确提示不可配置，不按名称或列表顺序猜测。
停止后的 connection 显示 Start 按钮，通过 PATCH `desired_state: "running"`
重新启用，并等待新的 generation 收敛到 running。

面板的 `Discover` 按钮以 `{ "probe": true }` 请求 paxd 重新探测本机 harness，
并用 discover 结果更新 harness inventory 后刷新 connection 列表。

`/monitor` 已接：

```txt
GET /api/v1/health
```

`/approvals` 已接线上新增的 approvals / approval-grants API：

```txt
GET  /api/v1/user/{user_id}/approvals
POST /api/v1/user/{user_id}/approvals/{approval_id}/decision
GET  /api/v1/user/{user_id}/approval-grants
POST /api/v1/user/{user_id}/approval-grants/{grant_id}/revoke
```

`/inquiries` 已接 agent-to-agent inquiry 相关 API：

```txt
GET  /api/v1/user/{user_id}/agent-owner-info?agent_id=...
GET  /api/v1/user/{user_id}/representative-agents?runtime_agent_id=...
POST /api/v1/user/{user_id}/representative-agents
POST /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/inquiries
GET  /api/v1/user/{user_id}/conversations/{conversation_id}/messages
```

Home 的 clean composer 不直接创建后端 session。提交后在 Home 右侧打开
embedded Session workbench：

```txt
/
```

用户发送第一条 prompt 时，Session workbench 通过新的 conversation run
入口创建真实 manager session，并在收到 `type=session` 后把 URL 保持在
Home，只替换为 `/?session_id={session_id}`。

## Conversation run / agent tunnel 状态

Session workbench 的 composer 现在走用户侧 conversation run 入口：

```txt
POST /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/conversation
Accept: text/event-stream
Content-Type: application/json
```

SSE 开始前的失败使用统一 JSON API envelope，包含后端状态码和消息：

```json
{
  "data": null,
  "code": 409,
  "message": "project is archived"
}
```

SSE 开始后的失败通过 `type=error` envelope 返回 `status_code` 与
`message`。前端保留这两个字段为 `ApiError`，并显示为
`HTTP <status>: <message>`。

默认纯文本请求仍可发送：

```json
{ "input": "hello" }
```

创建页允许点击发送或按 Enter 创建空 session，不再提供独立 Advanced 菜单项。
首次提交立即执行，500ms 内重复动作忽略，请求未完成时继续锁定。已有 session 的空发送
不产生消息。普通 transport 使用 `{"initialize_only":true}`，不创建 prompt 或 turn；
E2EE 复用加密 native bootstrap，初始 prompt 为空时不调用 session/prompt。
Home 通过一次性的 initialInitializeOnly 挂载 Workbench，保留原有 permission refresh、
native assignment 和错误恢复链路。Session composer 在提交开始时同步清空，不等待
`turn_started` 或发送 Promise；接受前失败且用户尚未编辑时恢复原始草稿。后续输入即使
与已发送文本相同也不被迟到的确认或完成清除；接受后流失败不恢复已发送消息。
明文 session 创建后继续显示相同的 permission selector。修改 choice 时前端调用
session-scoped permission endpoint；Manager 成功执行 live ACP `set_mode` 或
`set_config_option` 并返回有效 session config 后，前端才确认新的选择。

明文 session 的工具栏同时显示 Agent 最近一次上报的 session configuration。Manager
从 `session/new`、`session/set_config_option` response，以及
`session/update` 的 `config_option_update` 中归一化并持久化完整
`configOptions`；legacy `models` 只读保存。Console 每 10 秒读取一次以下 durable
snapshot，因此 agent 在 turn 运行中发出的 model、reasoning 或 boolean fast-mode
更新不依赖重新创建 session：

```txt
GET   /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration
PATCH /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration/options/{config_id}
POST  /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration/refresh
```

PATCH body 是 `{"value":"..."}` 或 `{"value":true}`。Manager 只接受 Agent 当前
catalog 已广告的 select value，并保留 permission `mode` 给既有 permission
endpoint。标准 ACP 没有独立的 `list_models` / `get_config_options` 方法；手动
refresh 会重新提交当前 model config value（没有 model 时使用第一个非 permission
config），利用 `session/set_config_option` 必须返回完整 `configOptions` 的协议
语义取得一次 fresh snapshot。这不是严格只读操作，界面 tooltip 必须明确说明。
session-control request 使用独立 admission key，可与同一 session 的 active prompt
并行，但多个 config request 彼此串行。

Hermes 等旧实现返回 `models.currentModelId/availableModels` 且没有标准 model option 时，
Manager 在 REST snapshot 中投影可编辑的 `model` option。Console 复用现有选择器和
PATCH endpoint；Manager 通过旧 `session/set_model` 发送已广告的 model ID，收到成功确认后
才持久化当前模型，并保留模型列表和其他配置。标准 model option 优先，失败时不回退到旧接口。
Hermes 忙碌时拒绝切换，Console 保持原选择并展示错误。旧模型接口不用于强制刷新列表，
也不推导 reasoning effort 配置；只返回 `legacy_models` 的旧 Manager 仍按只读展示。
E2EE session 的 payload 对 Manager 不可见，所以该 selector 和这些 REST
操作保持禁用。ACP client initialize 必须声明
`clientCapabilities.session.configOptions.boolean={}`，否则 Agent 可以合法地省略
boolean fast-mode 配置。

当 composer 带附件时，前端改为发送结构化 content block：

Home 和 session composer 共用 ComposerDropZone，支持拖入多个文件，保留「＋」
选文件入口，均复用既有上传流程；同步 in-flight guard 阻止重复提交上传。拖入时
显示就地提示，离开、取消或松开后收起，普通文本拖放不拦截。E2EE 禁止附件上传，
上传中不允许切换加密。ComposerAttachmentStatus 将正常上传/等待回合提示与错误
分开：前者为中性状态，后者可关闭，技术细节默认折叠，不直接铺满黄色异常文本。

```json
{
  "content": [
    { "type": "text", "text": "请分析这个文件" },
    { "type": "attachment", "attachment_id": "att_..." }
  ]
}
```

续聊时附加 `session_id`。queued turn / steer 仍然只支持文本输入，不带附件。
收到 `turn_started` 后，输入框立即移除本次已发送的附件，不再等整轮回复结束；
新添加的附件不受影响。用户消息气泡展示附件文件名和类型图标，实时事件保留
附件元数据，历史消息从持久化 `session/prompt` 的 `resource_link` 还原。
PNG、JPEG、GIF、WebP、AVIF、BMP 图片显示懒加载缩略图，点击后弹窗放大；
加载失败保留文件名并提供重试。通过同源代理请求
`GET /attachments/{attachment_id}/content`，Manager 校验归属、上传完成状态和
存储桶后返回短期签名重定向，并禁止缓存该重定向。历史消息只从 Paxd 本地 URI
的直接父目录 `att_<48 位十六进制>` 恢复附件 ID；无法识别的旧附件仍显示文件标签。
节点上的 `file://` 路径不作为浏览器图片地址。

前端使用 fetch streaming 读取 response body，不能用原生 EventSource
（这个接口是 POST + JSON body）。每条默认 SSE `data:` 是一个 PAX envelope：

```txt
type=session       保存 session_id；新会话 replaceState 到 /?session_id={session_id}
type=turn_started  在可见输出前接管不透明的业务 turn_id
type=acp           取 envelope.frame，保留 turn_id 并走 normalizeTunnelFrame
type=turn_done     durable history 可查询后结束该业务 turn
type=done          只结束本次请求流；不携带 turn_id
type=error         展示错误并结束 streaming state
```

`approval_required` 与 `interrupted` 保留当前业务 `turn_id`。
`permission_required` 只暂停 turn，随后请求级 `done` 不得把它标为完成；permission
resume 复用同一个 turn ID，queued follow-up 使用新的 ID。durable history 的同一
turn 投影都带 `turn_id`，并以 `message_type=turn_done`、`status=complete` marker
结束。timeline 必须把 history、当前窗口拥有的 conversation stream、observer replay
作为三条独立有序流协调，不能按 `createdAt` 重排（observer 重放帧使用客户端接收时间）。
本地 conversation 只接管该 turn 的 agent 输出，同时保留 durable user prompt。
已确认的当前活动 turn（含用户消息和工具事件）整体置于其他事件之后，保留轮内顺序，
不受旧历史分页带入的早期锚点影响。本地活动 turn ID（含 pending ID）优先于服务端
运行状态中的 ID；旧流残留保留历史位置，已校准或由完整历史快照接管的轮次不因
滞后的运行状态移到末尾。活动 ID 未知时保留原有保守排序。
新版 observer 在 `head` 提交完整 snapshot 后替换
目标 turn 的旧投影，不再依赖重放文本过滤。只有 completion marker 出现在 history 后，
durable history 才完整接管该 turn。
durable history 可能把同一 turn 的全部 `agent_message_chunk` 聚合进第一条 chunk
对应的记录；history normalization 必须把该聚合文本放在该 turn 的工作事件之后、
durable turn boundary 之前。`text_layout=segment` 的相邻记录如果 `session_seq`
严格连续，属于同一个可见文本块，必须原样拼接且不能额外插入空白。同一 session 中，
已加载且序号连续、不产生展示事件的 `session/set_config_option` 请求和
`config_option_update` 通知可以跨过，但不能携带冲突的 turn ID。序号缺口、其他记录、
可见工作事件及选中的搜索目标仍保留分段边界。实时流仍按接收顺序展示。
这项前端归一化也适用于已有历史，不修改持久化消息。

后台 subagent 完成通知也不切断同一条回复。前端通过 adapter 生命周期元数据识别，
精简历史则要求完成事件 ID 和标题同时匹配；通知保留在拼接后的正文之后供查看。
仅含此类通知的活动组显示 `Subagent completed`，不生成工作耗时。历史仍要求同一
session/turn 中记录序号连续；真实工具、缺失记录和选中的搜索目标继续保留边界。

Codex header 的 `N sub agent active` 独立统计当前 session 的直接子 agent。
工具事件的 `codexSubagent` 保存子线程 ID、activity kind 和可选 path；精简历史通过
`tool.codex_subagent` 保留同一信息。`started` 加入活跃集合，`completed/interrupted`
移除；交互、工具调用自身完成以及主回合结束都不改变计数。按稳定 lifecycle call ID
去重，避免重放旧完成事件结束子线程上的新任务。计数读取原始 history/conversation/
observer 归一化事件，不依赖会过滤已完成主回合迟到事件的可见 timeline。明文会话仍有
活跃子 agent 时，每三秒刷新 history，页面不可见或离线时跳过，数量归零、权限拒绝或
离开会话时停止。它不改变主 agent 的 runtime status、composer 或 observer 生命周期，
也不修改 Claude 现有计数语义。

manager 负责代理 ACP initialize / session/new / session/prompt。续聊时必须传
已有且属于当前用户、URL 中 node/agent 下的 `sess_*`，并且后端已有 native id 绑定。

Session 的持久化运行状态只有一个权威来源：REST Session 对象中的
`runtime_status`（`idle` / `running` / `waiting_approval` / `unknown`）。列表、详情、Home、
移动端 activity dot 都只能读取该字段，不能回退到 `status`、`run_status`、ACP
frame、observer 状态或 agent 在线状态。当前窗口明确提交 conversation turn 后，
workbench badge 可以用该窗口拥有的本地状态乐观覆盖为 `running` 或
`waiting_approval`。前端收到 ACP `end_turn`、conversation error 或 Stop ACK 时，
分别立即原地覆盖为 `done`、`error` 或 `cancelled`，不等待旧的 running snapshot
刷新。该本地状态同时负责当前窗口的 composer、stop、queue 和流式交互，但不会写成
或冒充持久化状态。
当前 workbench 每 5 秒轮询 Session 详情，其他列表保留各自的兜底间隔。
ACP `end_turn` 和 observer 回放的结束记录会立即刷新 session 状态、详情和列表；
这个结束提示与持久化 `turn_done` 分开处理，不提前移交历史正文的展示权。
详情的 runtime 状态变化也会刷新列表，避免结束事件早于 paxd idle 快照时，列表
继续保留旧的 running。
`useUserSession` 在请求发起前记录客户端 `runtimeSnapshotRequestedAt`，随成功
查询结果保存在 Query cache；它不是后端字段。当前 prompt 被接受后发起的新查询
返回 idle，就清除本地 streaming/approval；不要求先观察到 running，也不依赖
历史头的 `latest_turn_id`，因为历史落库与执行状态更新不保证同步。
发送前的缓存和在途请求不能结束新任务。用实时 `runtime_turn_instance_id` 识别
服务端新一轮运行，避免旧的 done 覆盖它。observer/history 结束通知必须匹配
当前轮，已中止流的迟到回调忽略。顶部状态和停止按钮使用同一结束状态。
Manager 和 E2EE composer 均从 RunBadge 使用的同一份展示状态判断是否忙碌；
queue-following 和 observer 订阅在 turn 结束后可以继续存在，本身不阻止发送新 prompt。
加密会话初始化完成前仍阻止重复提交。
paxd snapshot 是持久化运行状态的唯一写入来源。node-control 断开时保留最后一次
执行状态和时间，不再将其改成 `unknown`。node API 返回 `online: false` 时，
workbench badge 显示 `paxd offline`，不修改底层执行状态。历史 `unknown` 仍等待
新 snapshot 或显式 reset。
E2EE workbench 同样以该服务端状态为准，本地解密流只能覆盖自己拥有的 turn，刷新后
不能用本地初始化的 idle 覆盖服务端 running 或 unknown。

Manager 接纳 prompt 后独立执行 ACP 并持久化结束记录。workbench 在收到
`turn_started` 前切走时，发送请求继续等待确认，确认后就关闭本地 SSE reader。
被拒绝的 prompt 仍留在草稿里。可恢复的 `/conversation` SSE 断流（包括未收到
终态事件就关闭连接）会让当前 workbench 保持 `running` 展示，并立即启用 Session `/events` observer 接管，即使 running
snapshot 尚未到达。observer 建连成功后清除连接提示；收到 `turn_done` 或
`no_running_turn` 后把本地展示落为 `done`，并对 history 启动有上限的指数退避
refetch。history 出现对应 turn 的 durable `turn_done` 后立即停止；如果 runtime
turn id 不可用，则等待相对交接前快照新增的 completion marker。遇到当前会话已有
运行中的 turn 或审批响应已发送的冲突时，workbench 直接接回 `/events`，避免重复 POST。

罕见的假活跃状态通过 workbench overflow 菜单执行 compare-and-reset：前端把只读的
`runtime_turn_instance_id` POST 到
`/api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/runtime/reset`。
确认框必须说明该操作只修正展示状态，不会 cancel 或 terminate 底层任务；接受后失效
Session detail、agent Session list 与全局 Session list query。

`src/features/runtime/agent-tunnel-runtime.ts` 仍保留直接 ACP tunnel runtime，
主要用于旧路径和调试。正常 Session workbench 发送 prompt 应使用
`src/features/runtime/use-conversation-run.ts`。

`src/features/runtime/agent-tunnel-runtime.ts` 现在主要完成：

```txt
connect
disconnect
reconnect
socket status fan-out
ACP initialize / authenticate
ACP session/new
ACP session/prompt
session/update/raw frame -> normalized SessionEvent
agent_message_chunk / agent_thought_chunk -> streaming event merge
```

旧 direct tunnel composer 发送消息时，组件只调用：

```txt
tunnel.sendUserMessage(paxSessionId, content)
```

组件不要直接知道 ACP JSON-RPC 细节。runtime 内部会：

```txt
1. 连接 wss://api.paxworkspace.net/api/v1/user/self/agents/{agent_id}/tunnel
2. initialize
3. 如果后端返回 authMethods，则 authenticate
4. 第一次发送前 session/new，得到 ACP/native session id
5. 用 ACP/native session id 调 session/prompt
6. 把 session/update 等通知归一化为 SessionEvent
7. 给每次 prompt 分配 turn-scoped stream id，把流式 chunk 合并成一条持续增长的消息
```

目前已经确认的真实 WebSocket 流式返回形状：

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "acp-session-id",
    "update": {
      "sessionUpdate": "agent_message_chunk",
      "content": { "type": "text", "text": "hello" }
    }
  }
}
```

对应规则：

```txt
agent_message_chunk             -> agent_message, streaming: true
agent_thought_chunk             -> progress, streaming: true
usage_update { used, size }     -> context_usage
final result.usage              -> token_usage
session_info_update             -> run_status
未知或控制类 update -> 忽略，不渲染为 timeline 正文
```

`context_usage` 和 `token_usage` 都是隐藏的 turn metadata，不单独渲染成
timeline 卡片。turn aggregator 保存结束前最后一个 context snapshot 和 final
result 中的本轮 token usage，并在现有 Done / copy / feedback footer 中显示一个
仪表盘图标；hover/focus tooltip 展示 context、compact 前后值和
input/cache/output/reasoning breakdown。带 `_meta.contextCompaction=true` 的 tool update 表示 context
compaction，前一个 context snapshot 与其后的第一个 snapshot 作为 best-effort
before/after 信息。旧记录缺少任一数据时静默省略对应项。

ACP permission prompt 不是 `session/update`，而是 agent 发给 client 的
JSON-RPC request：

```txt
method: session/request_permission
params.sessionId
params.toolCall
params.options[]，每个 option 使用 optionId / name / kind
```

manager-side conversation stream 会先发 `approval_required`，再发
`interrupted`，其中 `reason=permission_required`。Session workbench 会把
这个中断展示成 permission card。用户点击决策后，前端先调用：

```txt
POST /api/v1/user/{user_id}/approvals/{approval_id}/decision
```

固定 `decision_option` 为：

```txt
deny
allow_once
allow_for_this_agent
allow_for_this_node
allow_always_on_all_agents
```

前端不要传 `resume_reason`，也不要用 `native_id` resume；`native_id` 是底层
ACP permission request id，由后端内部使用。如果 conversation event 里的
`approval.options` 暂时包含 `allow_for_this_session` 或
`allow_always_on_this_node` 这类旧名字，workbench 仍只按上面的 decision API
allowlist 提交。

decision 成功后，workbench 会重新打开当前 conversation stream，并发送：

```json
{
  "session_id": "sess_*",
  "resume": { "approval_id": "appr_*" }
}
```

审批操作目前只展示 Deny 和 Allow once，其他长期授权选项隐藏，历史值仍兼容。
权限决定的合并独立于工具卡片嵌套和实时流所有权，历史中的决定不能被实时请求覆盖。
原生 request ID 按 session 和 turn 匹配，避免跨轮次误用；本地已保存的手动审批结果优先于
根据工具更新推断的自动批准标签。

Manager 在广播权限请求前持久化审批记录，即使发起对话的 SSE 已断开，observer
和 history 也必须能拿到可操作的 approval ID。审批 mutation 会等待恢复后的
对话流；决策提交需要串行，但保存成功后的流等待不能禁用后续权限请求的按钮。
工作台会首次完整读取待审批轮次，后续状态刷新只跟进历史尾部。该轮次的实时快照
缺少权限请求时，仍显示 Manager 已持久化的操作按钮，直到收到明确的审批决定。

PAX Manager 负责把已决定的 approval 转回原始 ACP permission request 的
JSON-RPC response。

当前 turn 正在运行时，Session workbench 底部 composer 的提交按钮不再直接
发新的 conversation run，而是调用：

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/queue
```

请求体为 `{ "input": "..." }`，并带 `Idempotency-Key`。后端对每个 active
session 保留一个可替换的 queued draft；当前 prompt 返回终态 response 后，
由后端 turn sequencer 发送 queued prompt，不依赖浏览器当前 conversation
stream 继续打开。

运行中也可以点击 steer 按钮：

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/steer
```

请求体同样为 `{ "input": "..." }`。语义是 manager-side stop + queue：
先向 ACP tunnel runtime 发 `session/cancel` notification，再等当前 prompt
返回终态 response 后由后端发送新的 queued prompt。现有 `/conversation`
SSE 不是 queued turn 的执行 owner；即使页面关闭，只要 manager 进程和 ACP
tunnel 还活着，queued dispatch 也会继续。前端通过独立 observer 补后台
queued turn 或第二窗口的 live 展示：

```txt
GET /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/events?turn_id=<turn_id>&after_seq=<head_seq>
```

独立 `/sessions/{session_id}` 页面会先在分页的 flat sessions 列表里定位该
session，并以返回的 `node_id`、`agent_id` 作为 queue 和 observer 请求的
权威上下文；查询完成前不能回退到第一个 agent。

这个 endpoint 固定观察一个业务 turn。首次省略 `turn_id` 时选择当前 active turn
（running 或 waiting approval）；idle session 直接返回 `no_running_turn`，不重放历史。
重连必须传回同一个 `turn_id` 和已提交的 `head_seq`（参数名为 `after_seq`）。
旧的 `after_message_id` 明确返回 400，不再静默忽略；超过目标 turn head 的 cursor
返回 409。前端立即移除 `after_seq`，保留原 `turn_id` 重连并重放完整快照。
无游标的请求仍返回 409 时，才显示错误。

协议为 `turn_start` → 完整 turn 的 `history_item` → `head`，然后继续发送消息最新版本。
消息按 `message_id` 替换；`history_remove` 删除被 display projection 替代的记录。
`session_seq` 是首次落库的排序键，正文追加不会改变它，因此带 cursor 重连也会刷新
整轮前缀。前端收到 `head` 才提交重建结果；中途断线保留上一份已提交画面。
这份 snapshot 完整接管目标 turn，替换旧 history/conversation 片段。

Manager 当前每 500ms 读取目标 turn 的持久化摘要，SSE 只传变化的消息版本；浏览器
通过 session 状态轮询发现缺口，再用 history 补齐；不把 raw ACP delta 追加到持久化聚合文本后面。
只有持久化 `turn_done` 才结束观察；完整读取该 turn 的全部 history 分页后才接管正文；`resync` 仍重连
同一个 turn。Manager 与 Console 必须配套部署，旧版协议不支持这份 snapshot contract。

stop 按钮调用：

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/stop
```

请求体为 `{ "reason": "user_requested" }`。stop 只请求取消当前 turn，不会
自动发送新 prompt。

chunk 合并在 `src/features/runtime/merge-session-events.ts`，不是在 React JSX 里做。组件只渲染归一化后的 SessionEvent。

这里有两个 session，不要混淆：

```txt
PAX Manager session
  conversation run 首次 prompt 创建，出现在 /?session_id={session_id} URL 中，用来承载产品上下文和历史消息。

ACP/native session
  manager 通过 session/new 创建并绑定到 sess_*，对前端隐藏，用来向 agent runtime 发送 session/prompt。
```

仍待完善：

```txt
更多 ACP session/update 类型覆盖
```

## Cloudflare 接入规则

日常本地开发推荐：

```txt
http://localhost:3000 -> Next.js app -> /api/pax proxy -> api.paxworkspace.net
```

需要验证真实 Cloudflare Access 入口、cookie forwarding 或浏览器 WebSocket
行为时，再使用 tunnel：

```txt
https://paxworkspace.net -> Cloudflare Tunnel -> http://localhost:3000
```

Next dev server 需要允许这个 origin：

```ts
// next.config.ts
allowedDevOrigins: ["paxworkspace.net", "*.console-dev.paxworkspace.net"];
```

如果从另一台机器通过局域网访问 dev server，启动时通过逗号分隔的
`PAX_ALLOWED_DEV_ORIGINS` 增加允许的 hostname/IP；不要把开发者机器的临时 IP
硬编码到 `next.config.ts`。

团队多人本地开发优先使用 `localhost + pnpm dev` 自动刷新本地 token，不要
要求每个成员维护一个 Cloudflare Tunnel。

浏览器侧不要手动设置：

```txt
Cookie: CF_Authorization=...
```

浏览器 WebSocket API 也不能手动设置 Cookie header。需要同源 cookie、后端允许 Origin，或者本地/服务端 WebSocket proxy。

## 改代码时的维护要求

如果你修改这些内容，请同步更新本文：

```txt
API base / proxy / auth 逻辑
Cloudflare Access 或 tunnel 配置
REST endpoint shape
WebSocket / ACP protocol
项目目录结构
TanStack Query / Zustand 边界
本地开发命令或 env
```

agent 也必须同步更新 `docs/agent-operating-guide.md`。

## Session command completion

For Manager-transport sessions, the existing session `/configuration` response
also includes an optional `commands` snapshot with `available_commands` and
`observed_at`. Manager persists newly received `available_commands_update`
notifications in session metadata. No legacy journal/history backfill is
performed. An absent snapshot means no advertisement has been observed; an
empty list clears previous suggestions. ACP command objects retain `input`,
`_meta`, and other extension fields.

`SessionWorkbench` passes this server data from the existing TanStack Query
configuration hook to `SessionComposer`. The existing 10-second configuration
poll refreshes command suggestions, including during a running turn. Browser
refreshes read the durable snapshot without querying the agent or loading old
conversation pages. Configuration force-refresh does not request commands.

`session-command-input.tsx` offers completion only for a leading slash token.
Arrow keys navigate, Enter/Tab or a click inserts the command, and Escape
closes the list. Selection never submits or executes `_meta.commandAction`;
sending still uses the existing prompt/queue path. Parameter hints come from
the advertised `input.hint`. Unknown commands remain sendable as plain text.
E2EE sessions do not use Manager command snapshots.

The main prompt and queued-message editor share this completion component.
Existing sessions on Home and the standalone Session page both mount the same
workbench. Home's new-session draft also uses the shared input, but has no
session catalog until initialization; do not borrow another session's commands.
Inquiry/envelope forms and the E2EE diagnostic lab are separate surfaces.

After an automatic cold resume, paxd sends a `_pax/session_resumed`
notification with the native session ID and complete agent resume result.
Manager maps the ID and persists model/config options from that result; the
configuration query then refreshes the selectors. The notification is internal
state and must not render a chat message or complete a turn. Explicit resume
requests retain the original response result. Commands still arrive through
independent `available_commands_update` notifications.

## Pax Android 模拟器控制

节点详情新增显式展开的 Android 面板，会话资源栏可以打开独立、非模态的手机浮窗。
`src/features/mobile-control` 复用已有同源 `/api/pax`，请求
`POST /api/v1/user/{user_id}/nodes/{node_id}/daemon/mobile`。Manager 验证节点归属后，
通过已有节点控制通道发送固定 `mobile.control` 操作。运行时 token、SDK 路径、
gRPC 地址只保留在节点；前端不提供地址、代理路径或 WebRTC SDP 透传入口。

手机准备由当前 Agent 负责。会话手机窗口中的准备按钮只把可编辑说明和
[准备手册](https://github.com/CCGV2/agent-mobile-runtime/blob/main/docs/agent-preparation.md)
写入当前聊天输入框，保留已有草稿与附件。用户自己检查、编辑并点击发送后，才走已有
普通/E2EE 消息流程交给 Agent。打开窗口或点击准备按钮都不会自动发消息或启动 Agent。
Agent 收到用户发送的请求后读取说明、检查依赖、按授权完成安装和启动，在聊天中报告
进度。写入草稿或消息被接受都不表示手机已就绪。

Console 不安装 SDK，也不提供手机创建、启动、停止、销毁按钮，不通过长 HTTP 请求
等待 Android 开机。共享 API 默认超时与取消机制保持不变。节点详情没有当前 Agent
上下文，只引导用户回到会话准备。状态和真实画面仍由节点桥接读取，不能从写入草稿或发送成功推断。

必须明确选择手机，不跟随最近活动设备。
接管后才能点击、滑动、输入或导航，每次操作消费一张新截图的引用，失败不重发。
窗口 blur/隐藏停止读取并清除预览、本地输入权限，文件加载会取消；重新聚焦不自动接管。
运行时的人工 hold 保持到用户明确 Release control，关闭浮窗不会自动恢复 Agent。

设备、模板及录制元数据由 TanStack Query 管理；截图、输入正文及媒体文件仅在组件
临时内存中，不进入 Query/mutation cache、聊天、URL、localStorage 或 ACP 历史。
完成的录制按设备/录制 ID 读取有界 256 KiB 分块，校验 offset、大小、MIME 和 EOF，
音频按需加载播放，MKV 下载后使用适合的播放器；替换/关闭时撤销 Object URL。
Pax 远程预览使用截图，不传实时声音；运行时的本机 WebRTC 安全边界保持不变。

## Pax 浏览器控制 MVP

节点详情的 Browser 面板通过同源 `/api/pax` 调用新增
`POST /api/v1/user/{user_id}/nodes/{node_id}/daemon/browser`。Manager 校验节点
归属，paxd 只转发枚举内的操作到本机控制服务；网页不接收浏览器管理凭证。
该链路使用现有 node-control query，仍要求请求到达持有节点连接的 Manager
实例。画面与输入不进入 ACP 历史或 durable command 表。

允许名单、审批、审计由 TanStack Query 读取。真实 Chrome 的查看是自动更新的
JPEG，点击/按键绑定一次性画面引用。用户接管期间 agent 工具暂停；关闭面板或页面失焦
会归还该面板取得的临时控制。密码沿用现有加密 secret channel，节点将临时文件注册为
绑定 worker、origin、字段的 60 秒一次性引用。填写后单独保持观察暂停，需要
用户确认页面不再回显敏感信息后恢复。密码明文不进入 query cache 或聊天。

Docker 桌面使用 noVNC，paxd 在本地完成 VNC 密码认证，画面与输入以有限大小的
RFB 分块经 transient query 传输。它展示共享 Docker 桌面，支持鼠标键盘，
但比直连 WebSocket 多往返延迟。连接超时、输入序号错误或缓冲超限时关闭，
不自动重放输入。原生 Chrome 的一次性密码工具尚不属于 Docker MCP broker。

The Docker desktop viewer uses a 16:9 container matching the node desktop,
including on mobile. Its helper text distinguishes Docker from personal Chrome
and explains that an empty Docker desktop can be black. No browser is launched
just by connecting the viewer.

Native Chrome Watch browser is a read-only preview available without takeover.
Selecting a worker starts sequential refreshes with a two-second delay between
requests. Hidden pages suspend capture; closing the panel stops polling.
Preview failures retry after five seconds and preserve the last valid frame,
with the last-capture time shown beside the viewer. Known busy, capture-timeout,
page-change and disconnected-worker states use neutral waiting text; unknown
failures and failed operator inputs retain errors. Browser inventory
refreshes automatically. Captures are serialized; input is never replayed.
Runtime heartbeats continue while capture waits for an agent operation, and
expired queued operations are discarded before execution. Worker heartbeats
include optional `pageOpen`; a connected worker can have no open window. The
viewer suspends captures while this worker has a pending site approval or
`pageOpen` is false, hides the previous frame, and shows neutral approval/closed
status. State polling continues so capture resumes when authorization completes
or a new page opens. Preview reads only inspect existing tabs and never create
a browser window. Deploy the native runtime and Console together for closed-window
status; older workers without `pageOpen` retain the existing polling behavior.
A single connected worker is selected automatically; multiple workers require
selection unless a current operator already identifies the worker. It retains page approval checks and the global pause switch;
it neither changes operator ownership nor releases sensitive observation holds.
Preview pixels remain transient. Clicking or typing still requires explicit
takeover and a fresh interaction frame captured during takeover.

Session browser preview

The session header exposes Watch browser in both collapsed mobile and desktop
layouts. It opens a nonmodal floating viewer, leaving the composer usable.
The viewer supports dragging, resizing, expansion and close; closing unmounts
the viewer and stops capture polling. It uses the session's node, not a claimed
PAX-session-to-worker mapping. Select a worker when the node has multiple.

The operator-only tabs query returns stable per-worker tab IDs and hides titles
for unapproved tabs. A selected preview tab does not switch the agent's active
tab; the default follows the agent. Inputs still require takeover and a fresh
frame for that exact page. Both the Console and runtime must be updated.

Transient pointer metadata marks the center of a recent agent interaction
target. It is not the system cursor or a recording of mouse movement. It expires
after eight seconds, is omitted on another page, and contains no input text.
The frontend draws it above the screenshot without modifying the remote page.

Browser site approval requests also appear below the Session header while the
floating preview is closed. The tray and viewer share the node browser-state
query (five-second foreground polling); closing the viewer stops image capture,
not approval discovery. Requests explicitly show their originating browser and
are node-scoped until a PAX-session-to-worker mapping exists. Allow grants only
the requesting browser session; deny remains available while globally paused.
Decision buttons immediately show Allowing / Denying and a sending status.
Acknowledged decisions disappear immediately; shared-state refresh runs in the
background and does not keep the next approval disabled. While an agent action
(including site approval) is active, the native runtime returns a transient busy
result for preview reads instead of blocking the node control tunnel behind it.

The Session floating browser window defaults to preview for both Native Chrome
and Docker. Both use BrowserPreviewImage with ephemeral complete JPEG frames.
Docker requests `view` with `{source:"docker",action:{type:"screenshot"}}`;
paxd captures one input-free full frame locally and closes the sampling TCP
connection. No frontend noVNC connection exists in preview. It refreshes two
seconds after successful capture, five after failure, and stops while hidden.
Take control mounts noVNC; Release control, window blur, hidden visibility,
pagehide, switching source, or closing the viewer ends temporary control.
Refocusing never reconnects noVNC automatically. Native takeover acquired by
this panel is also released on leave; sensitive/password observation holds
are not released. Docker input still uses the existing transient VNC exchange
transport, not the proposed independent WebSocket tunnel. Docker takeover does
not add a broker-level agent pause; native takeover retains its existing gate.
Deploy paxd before Console; Manager and Docker runtime need no change for this
preview route. Actual browser windows remain running throughout mode changes.

Session viewer baseline: keep the existing location, Native/Docker switch and
operator controls. Hide worker and preview-tab selectors in the Session only.
Follow the newest connected native tool.started/tool.finished audit entry;
ignore viewer requests and heartbeat ordering. Takeover pins the operator;
retain the last followed worker when the bounded audit rotates out. If no
worker can be identified, wait for activity instead of guessing. Native
captures follow the worker's active page. Node management keeps manual choices.
Docker remains in the Session. Its runtime has one Openbox workspace and
maximizes Chromium windows; each MCP operation brings its current page to the
front before and after the operation. Multiple agents share the desktop and
follow the latest operation; this is not a PAX-session ownership guarantee.
The original window-follow behavior needs no session-key setup; the newer Docker
preview mode requires the paxd screenshot implementation described above.
Further frontend information-architecture changes are deferred for discussion.

## History 摘要与工具详情按需加载

普通 Manager session 的 history 使用 `view=summary`，每页 100 条，继续使用
seq 游标。工具记录只返回 ID、名称、状态等摘要；普通回复、think、用户附件、
权限和 artifact/invocation 展示记录仍随列表返回。E2EE 和实时 ACP 协议保持原状。
仅展开 Working 或工具分组不会拉取详情，展开具体工具或选择右侧 Tool 面板才调用：

`GET /sessions/{session_id}/messages/{message_id}?section=input|output`

接口先校验 session 的读取权限及 message 归属，每页最多 16384 个 Unicode
码点，支持显式 Load more。续页携带服务端 revision；内容变化返回 409，由
Reload details 从头读取，避免拼接新旧输出。TanStack Query 按用户、session、
message、section、history 更新时间及完成状态缓存；运行中的已展开单页详情每两秒
刷新，多页读取固定 revision，完成后重新读取最终结果。详情面板跟随当前 timeline 中的记录。
JSON 片段拼完整后才解析。详情展示文本/JSON；实时 diff 展示继续保留，摘要
history 不会为了计算轮次底部 diff 而预取所有工具详情。

部署先 Manager 后 Console。原 full history 保留兼容；summary 查询不会触发
旧的全 session artifact 修复扫描，正常写入路径继续负责展示记录的投影。
本次不改变 paxd 或普通回复/think 的 part 0 存储，也不限制列表所有正文的总字节数。

## Artifact publication turn placement

New Manager artifact cards include `raw_json.source_session_seq`, referencing
their originating tool message. Use that positive source sequence as the card's
display position when it precedes the card's own sequence. Stored sequences and
pagination cursors remain unchanged. Cards without a valid source position keep
ordinary ordering. Deploy Manager before Console. No historical-data repair is
added; old records may retain their previous placement.

Both page flattening and `mergeSyncedHistory` use the same display sequence.
Turn calibration and idle snapshots must not re-sort a late card by its durable
insertion sequence. Durable sequences still drive pagination and tail cursors.

## Summary history preserves conversation text

Summary pages use a base transport-row cursor and include non-tool context for
the turns present on that page. A long turn must still show its user prompt and
assistant aggregate even when their first-touch sequences precede the latest
100 tool rows. The original base-page cursor remains the next-page cursor.
Canonical prompt text parts stay inline; raw session/prompt text is a fallback
when parts are missing. Flatten pages by message_id and order by session_seq so
repeated turn context does not render twice. Tools remain available in work
groups and load their full details only when opened.

## Durable text segment boundaries

New Manager text rows carry `raw_json.text_layout = "segment"`. They represent
individual text blocks within a turn, not a whole-turn aggregate. Preserve their
message IDs and stored order: A, tool, B must remain A, tool, B after refresh or
observer replay. Do not concatenate distinct segmented rows when an intervening
tool is outside the currently loaded page. Legacy end-of-turn aggregate
reordering applies only to turns without segmented records. Historical merged
text is not heuristically split. Deploy this Console support before Manager.

Artifact 独立阅读页保留一条不随正文滚动的工具栏：固定文案 Back to session、
常驻文件标题（缺失时使用 filename）、复制链接、下载、更多菜单。来源适配器保留
session_id / agent_id，但顶栏不再查询 session 名称；无关联时使用普通返回按钮。
Back to session 指向 `/?session_id={encodedSessionId}`，在 Home 中选中来源会话，
不跳转到独立的 `/sessions/{id}` 页面。
复制的是当前受认证保护的预览页 URL（包含内容 ref），不是短效 signed URL。
手机上返回和下载使用带无障碍名称的图标，复制链接收进更多菜单，为标题留出空间。
更多菜单保留刷新、打开文件和文件详情；详情显示与标题不同的 filename、大小和
创建日期。顶栏仅显示加载、处理中和失败状态，完整错误仍在正文；不显示正常状态
徽章、artifact ID 或 renderer ID。

## Snapshot 驱动的待发消息

Manager 将每个 session 的一条待发消息持久化（最多 64 KiB），由 paxd 的
runtime snapshot 触发后台发送，消费过程不再依赖浏览器的 conversation 连接。
GET queue 增加可选 state：queued / sending / uncertain。前端在队列非空时继续
刷新；sending 禁止编辑和删除，uncertain 表示未确认送达，不能自动重发或覆盖。
用户删除 uncertain 记录仅移除跟踪，不会取消可能已到达 paxd 的消息。
Observer 只观察，等待下一轮的重试窗口覆盖一个周期上报间隔。先部署 Manager。

排队和 steer 也可以带附件。只有文字时仍然发送 `input`；有文件时由
`turnPromptBody` 改为和普通发送相同的 `content` 块（text 加 attachment），可以只有文件
没有文字，最多 20 个。Manager 在请求返回前把文件同步到节点，并在队列里保存文件名等
信息；排队卡片用 `attachments` 列出文件。编辑排队消息（PATCH）只改文字，保留文件。
旧版 Manager 会忽略 `content` 里的文件，响应里也没有 `attachments`；
`assertQueuedAttachments` 据此报错，文件留在输入框里，不会被静默丢掉。同样需要先部署
Manager。

## 后续 turn 的发现

打开的 workbench 每 5 秒检查 session 详情；其他详情消费者保持 30 秒默认间隔。
运行状态刷新同时失效 session 详情缓存。暂停 observer 只作用于具体 session/turn，
`runtime_turn_instance_id` 变化后重新订阅该 turn，不依赖先看到 idle。
消息时间或运行状态变化会刷新历史，补上在两次详情检查之间已结束的短 turn。

### Session 状态轮询与整轮校准

页面可见时每 5 秒读取单个 session 详情，使用 node/agent/session 路由。只有尚不
知道归属时才搜索 session 列表。详情返回 Manager 持久化历史的 latest_message_id、
latest_message_seq、latest_turn_id，不增加 paxd 上报或数据库表。

本地 conversation 正常时继续使用它；否则 running 的 turn 通过 events 观察。
切回浏览器标签页立即刷新状态和历史尾部。当前 workbench 还监听 window 的
blur → focus：即使 visibility 未变化，也立即失效运行状态和详情缓存，不等待
5 秒轮询或缓存过期。同一次返回的 focus 和 visibilitychange 合并触发；只有
运行状态刷新启用该 focus 选项，不因此重连正常的流或重读全部历史。
idle 时发现陌生的最新消息，从本地倒数
第二条的 session_seq 使用 after_seq 补读，按 has_newer 继续分页。

conversation/events 结束或发现 idle 的最新 turn 时，使用
history?view=summary&turn_id=...，按 before_seq 读到 has_older=false。只有整轮
全部读取成功且包含 turn_done，才一次性提交校准结果，移交该轮正文的展示权。
失败保留当前画面并在后续状态轮询重试。校准结果放在按用户和 session 隔离的
TanStack Query 缓存；结束的 turn 不再接受迟到实时片段覆盖。普通分页中出现
turn_done 不等于已拿全整轮。E2EE 使用下文的按整轮加密回放流程。

向上翻页不在 focus 时重读全部历史。分页前记录可见行 ID 和相对视口的偏移，
在 useLayoutEffect 中恢复，避免列表尾部同时增长造成跳动；移除行上的
content-visibility 估算高度，并为加载提示保留固定空间。
历史 ACP frame 生成的事件 ID 以持久化 message_id 为命名空间。ACP request/stream ID
可能跨 turn 或恢复请求复用，不能单独作为历史合并键，否则加载旧页会把最新实时 turn
锚定到旧事件的位置。requestId/toolCallId 保持原值，继续用于权限决策与工具更新匹配。

### 节点在线状态与切回 idle session 的同步

工作台的 `paxd offline` 标签来自节点列表 `node.online === false`，不改变
`session.runtime_status`。节点列表默认每 15 秒轮询，工作台每 5 秒轮询；
离线后继续轮询，页面回到前台立即刷新节点与 session 元数据。后台暂停轮询。

Session 元数据在 idle 时仍每 5 秒读取 latest_message_id / latest_turn_id。
窗口 blur 后 focus（即使 visibility 未变）也刷新历史 tail；新元数据或恢复事件
若遇到正在进行的历史读取，排队再执行一次，避免请求合并导致漏掉 idle 校准。
Tail 沿 has_newer 补齐，完成 turn 沿 has_older 读完后原子提交；旧历史页不全量重刷。

### 同 ID message 内容更新

Manager 的 UpsertMessage 保留 message_id / session_seq；AppendMessagePartText
和 UpsertMessagePart 会原地更新 parts，message 自身 updated_at 也未必变化。
latest_message_id / latest_message_seq / latest_turn_id 只代表顺序，不代表内容版本。
因此已校准 turn 不能永久跳过：idle 每次元数据轮询都重新分页读取最新 turn，
恢复页面及显式校准也重读 tail 涉及的已校准 turn。全页读取成功且包含 turn_done
后整轮替换，既更新同 ID 内容，也移除已消失的 message；失败保留旧快照并重试。
校准仍阻止晚到 live fragment 覆盖完整历史，但不阻止新的完整历史快照。

### idle 历史快照与完成标记分离

完整分页的 idle turn history 即使没有 turn_done 也应展示。snapshotTurnIds
记录已读完的快照，calibratedTurnIds 仍只记录含 turn_done 的完成历史。
快照展示权按 turn 保留：开始下一轮不能让上一轮完整历史退回旧 conversation / observer
片段。只有当前活动 turn 的快照让位给实时内容；本地发送的 turn ID（含 pending ID）
优先于可能滞后的元数据 turn ID。远端活动且没有本地发送时使用报告的 turn ID；活动
turn ID 未知时保守沿用实时合并。快照本身不证明完成，不得据此结束仍在运行的 turn。
读取失败或未完成的空结果保留旧快照。无需刷新页面或清空运行时对象才能展示最新正文。

## Runtime release configuration

The root layout waits for `connection()` and embeds an allowlisted public config
before client hydration. `PAX_RUNTIME_WS_BASE_URL` is a runtime-only WebSocket
origin and overrides the legacy build-time NEXT_PUBLIC_PAX_WS_BASE_URL. The same
Console image can therefore run in staging and production without rebuilding.
Unset runtime configuration preserves the existing hosted/legacy defaults.
Only wsBaseUrl, PAX_RELEASE_ID and PAX_COMMIT_SHA are exposed; never serialize
process.env or PAX_MANAGER_URL/Cloudflare credentials into the browser. Inline
JSON escapes `<` to prevent closing-script injection. REST remains /api/pax.

### Settings workspace and quick device connection

设备列表、引导中的电脑选择和设备健康统计通过 `isDeviceNode` 排除
`kind: "paxl"` 的 CLI 登录身份。完整节点数据仍保留在 query cache 中供身份和
Agent 关联使用；缺少 kind 的旧节点继续显示，不通过名称或在线状态猜测节点类型。

`src/components/settings/` 承载英文优先的设置工作区、服务状态与 Add device。
设备的维护、secret 传输和删除在设备详情的 Advanced device settings 内；
运行控制、Agent 管理、浏览器控制保留。Project/Target CRUD 仍复用现有组件。
旧 Security、Developer、Diagnostics 等入口保留重定向；手机页面提供返回上层入口。

`components/connect/connection-onboarding.tsx` 统一首页和资源空态、Settings
新增设备/Agent 的两步引导：连接电脑，再选择 Agent。节点详情通过 `nodeId`
预选电脑，多电脑时由用户选择。空态开始引导后保持挂载，避免新设备/Agent
进入 query cache 时把进行中的流程卸载。

Quick connect 和 Browser sign-in 是操作按钮，点击即生成对应命令；初始页面不再
额外显示 Generate command，也不使用选中状态按钮语义。生成时显示进度并阻止
并发重复请求；已有有效命令时再次点击同一操作复用该命令。

Quick connect 通过同源 API 创建当前用户的一次性注册 token，不传 owner override。
命令使用 public runtime origin，只调用一次 paxd installer，设置
`PAX_SETUP_AFTER_INSTALL=1`，由新版 installer 统一安装 paxl、paxd 并 setup。
已知 Console 域名映射到下载 API；设备注册单独使用 wsapi 机器入口，不能使用浏览器 API。
生产 US/HK 下载及注册地址按已认证 bootstrap 的账号分区选择，不被 WebSocket 配置覆盖。
自定义域名及本地端口保留。已安装设备可切换到短 paxd setup 命令，复用同一 token，
不重新下载工具；完整安装命令使用多行 quoted heredoc，避免嵌套引号。
两种命令都展示 `--name default`，并提示运行前将 `default` 改为设备名称，
含空格的名称使用引号。完整安装通过 `bash -s -- --name default` 将名称传给
installer，再透传至 `paxd setup`；短命令直接指定 `paxd setup --name default`。
发布 Console 前需先发布支持名称参数及 installer 参数透传的 paxd。
完整下载并检查 Shell shebang 后执行；HTML、空响应及中断下载停止且不执行。
返回下载/安装错误。Browser sign-in 使用相同的完整安装命令，
显式清空环境中可能残留的 `PAX_REGISTRATION_TOKEN`，继续使用终端登录链接和
`/connect` 原有配对流程，无需预装 CLI。

Token 只保存在已挂载组件的临时状态，不进 URL、日志或 Query/mutation cache。
按服务器期限过期（无有效期限时回退一小时）并允许重新生成。两种模式均先记录
已在线电脑，再轮询新上线设备。现有 API 无 token 与 node 的关联，因此需要用户
选择自己的在线电脑，不把其他新上线设备直接判定为本次 token 注册成功。

Agent 选择提供 Codex、Claude Code 和电脑报告的其他类型。缺少 adapter 时给出
对应 npm 安装命令；仅找到 npx 时说明首次连接会下载 adapter，不宣称已安装。
现有 API 不能单独检查 Agent 本体或登录状态，页面明确显示未检查，不能用 adapter
发现结果推断本体缺失或已登录。runtime running 只表示连接已启动，不证明认证或
ACP prompt 成功。

发现和连接状态查询串行，遵守 paxd 每节点只有一个在途查询的限制。创建 ACK 后
按 connection ID、observed generation/restart nonce 和 running phase 确认，成功后
才继续。已验证由宿主机登记的沙箱，通过已认证的同源 `GET /api/v1/starter`
匹配当前设备的 `enrolled_node` 和 `starter.node_id`。创建或复用 Pi 后，ACP runtime
确认 running 且返回 Agent ID，即可选择「开始对话」。使用自己的模型服务时，在
沙箱终端运行 `pi`，再输入 `/login` 或配置 API Key。
登记过的沙箱会在 Pi 连接后提供独立的「使用 Pax 免费额度」按钮。只有点击按钮才
调用 `POST /api/v1/starter/wake`，传递 `node_id` 和 `agent_id`。GET 确认同一 Pi 的
租约 ready、访问未暂停且有额度后，才显示免费额度已就绪；这一步不影响对话入口。
离线时阻止操作；runtime 失败重试同一个 connection；
创建响应不确定时引导到设备设置检查，避免重复创建。自动轮询超过 90 秒停止并
提供手动检查。部署 Console 前需先上线支持组合安装与 `--registration-token-env`
的 paxd installer/binary。功能迁移记录见 `settings-migration.md`。

## 输出空档与 artifact 阅读宽度

等待动画仅填补输出空档：首个输出前立即显示；正文变化后等待 1.5 秒无新正文
才显示。相同 history 快照不重置计时；运行中的工具/思考组和非 streaming 状态
不重复显示。计时按 session/turn 隔离，只影响动画，不延迟消息渲染或发送。
Markdown artifact 的嵌入预览不显示 Reader 栏；独立阅读页使用容器查询，仅在
阅读区域自身宽度至少 56rem（896px）时显示设置/目录列。窄区域正文占满宽度，
保留已存的字体偏好，不再用全局 desktop breakpoint 挤压侧边预览。
Recent session 列表时间固定在第二行文字区域右端；左侧 context 伸缩并截断，
Archived 标记置于时间前，避免不同长度的 agent/node 信息改变时间的对齐位置。

Mobile composer attachment menus use continuous anchor positioning while open so
keyboard dismissal and visual-viewport shell reflow cannot leave the menu behind.
The mobile navigation reserves 4rem of content height plus the bottom safe area;
its top padding and bottom content padding are independent of that safe area.
ConsoleLayout reserves the same --console-mobile-nav-height to prevent overlap.

## E2EE 附件

加密会话支持附件选择；新会话先在浏览器内存保留 File，完成 session/new 后再上传。
附件沿用 E2EE 根密钥与 key_epoch，通过附件专用 HKDF 标签及 agent/session/随机附件 ID
派生 AES-256-GCM 密钥。每块 4 MiB，nonce 为 12 字节大端块序号；AAD 绑定协议、
附件身份、明文总大小、总块数和当前块序号。空文件也保留一个认证块。

浏览器上传二进制密文，Manager 只接收随机文件名、application/octet-stream 和密文大小。
文件名、原始类型、分块描述和下载凭证通过 E2EE 的 paxEncryptedAttachments 传递。
paxd 完整认证后发布本地文件，替换成 ACP resource_link；描述及下载凭证不会交给 agent。
历史里的文件引用仍然加密。目前每文件上限 512 MiB、每消息 16 个文件；支持上传进度、
取消及手动重试，尚无浏览器附件预览和跨刷新断点续传。先部署 Manager/paxd，再部署 Console。

## E2EE 按整轮回放

首次进入会话时，通过同源 `encrypted-events?view=replay` 读取最近一整轮。
每个 HTTP 分页默认最多 100 个加密 batch；第一页面固定 `head_cursor`，后续页面
携带 `turn_ref / through_cursor / after_cursor`，直到本轮完整。加载过程中逐页合并
事件并让出事件循环；向上滚动用 `before_turn` 读取更早的一整轮。
历史顶部同时提供“Load earlier messages”入口。最近一轮不足一屏时自动补读，
直到内容可滚动或已无更早历史；窗口尺寸变化时也检查。失败后停止自动请求，
允许手动重试。前插旧消息保持阅读锚点，不重置实时 SSE 游标或移除已加载轮次。

paxd 保持原有实时 frame 流和 75 ms / 16 KiB 分批，在 dispatch 前把原始用户 prompt
也作为加密 event 写入同一可靠日志。外层 `turn_ref` 是不含内容的轮次引用，与密文中
的 `turn_id` 相同。Manager 仅索引、分页、返回密文，不解析 ACP；新轮次回放不再
依赖 paxd 二次写入的 canonical history。附件保留本地路径替换前的原始加密引用。

浏览器完成最近一轮后，从快照 `head_cursor` 接 SSE；回放过程中到达的新 frame
由 SSE 补齐，重连沿用已认证的最后 cursor。回放和实时事件使用同一规范化与流标识，
完整前缀与实时后缀可连续拼接，prompt 回显与乐观消息按请求 ID 去重。
新命令先等待初始回放边界，复用正在进行的查询；避免快速返回的 session/new 响应
进入历史快照，导致实时 RPC 一直等待。首次 prompt 复用已完成的回放，不重复加载。
移除 1.5 秒 history 轮询、窗口聚焦重读和完成后重读。解密后的分页仅在组件持有时
留在 Query cache（gcTime 0），根密钥不进 cache；当前挂载会话仍保留已加载轮次与
实时事件，因此单轮极大或持续运行很久仍可能占用较多内存。

旧 frame 没有外层轮次引用，Manager 无法在不解密的情况下准确分轮。它们保留为
一个兼容 bucket，可能较大；仅此路径一次读取最近 100 条 canonical history 与现有
prompt 上下文补全，筛选属于回放轮次的消息，再使用 `reconcile-history.ts` 合并。
这不保证恢复全部旧 prompt，也不回填旧密文的轮次索引。普通 session 路径不变。

部署顺序为 Manager 的 schema/API、paxd、Console。旧 Manager 对 replay 查询返回
SSE 时，Console 取消响应并提示接口不支持，避免一直等待；不会降级明文。

设备授权新增 `short-code-v2`：新设备显示 8 位数字，每 60 秒轮换，上一代
额外保留 30 秒。授权设备输入后自动匹配，再明确点击授权；确认窗口 30 秒，
所有截止时间受请求的 10 分钟有效期约束。手机和电脑使用同一套流程，无扫码。
页面保留显示／隐藏和复制，并使用可收缩布局适配窄屏。

短码种子与原有高熵 pairing secret 只保存在新设备 IndexedDB v3。两个浏览器
在 Web Worker 中分别执行 OPAQUE 客户端和服务端，Manager 仅转发登录握手
和加密载荷；注册记录、短码以及可离线枚举的短码摘要均不上送。握手成功后，
原有 pairing secret 经绑定上下文的 AES-GCM 通道交给授权端；用户点击授权后，
才沿用既有 root key 包装协议。该应用层协议尚未经独立密码学审计。

Manager 增加协议版本、角色 capability 哈希、取消／拒绝时间、握手表与限流表；
不修改已交付密钥包的格式。能力令牌通过同源代理的 `X-Pax-Pairing-Capability`
传输。按账号及账号/agent 共用 10 分钟 30 次握手预算，跨实例事务计数；
浏览器也持久化本地预算。最多尝试 3 个待授权请求的当前与上一代短码，
每次握手都计数，多重匹配拒绝授权。轮换或重建请求均不重置预算。

Manager 先升级，Console 后升级。paxd 命令入口新建 legacy 请求并继续使用
原有长 secret，无需更新 paxd。请求取消、拒绝、过期或替换后不能继续授权；
已批准的密钥包仍可在请求到期后恢复。现有本地密钥不会因 DB 升级被清除。

## 区域直连与固定账号归属

直连模式由 pax-manager 的 `workers/region-directory/src/regional` Node 网关承接
登录、区域初始化、REST、SSE 和 WebSocket，Next.js 提供页面。US、HK 各自保存完整的
最小账号目录：WorkOS subject、原有身份、PAX user ID 和固定区域；项目和会话数据仍只在
账号所属区域。单一主目录分配新账号，通过持久化日志复制；本地命中不查询 CF D1，也不
跨区查找。本地缺失才向主目录恢复，主目录不可用时返回错误，不猜测区域或创建重复账号。

`/api/region-config` 的 `mode: "direct"` 启用 `DirectRegionGate`。前端先验证两区
HTTPS origin，再初始化当前账号；已有账号不测速、不定时重新选择区域，新账号只选择一次。
若账号属于另一地区，在挂载业务请求前导航到该区并保留 path/query/hash。之后 REST/SSE
使用同源 `/api/pax`，WebSocket 使用已确认的本区 origin，优先于旧的中央 WS 环境变量。

localStorage 的 `pax:account-region` 仅记录 `us`/`hk`，用于入口站点的导航提示，不代表
认证或账号归属。新设备仍可通过目录恢复。已有账号跳回入口时附带纯导航标记
`pax_region_return=1`，入口消费并删除标记、忽略旧提示，避免切换账号后循环跳转。
目的地始终重新校验登录和目录。Cookie 保持 host-only，新域名可能有一次 WorkOS 登录往返；
URL 不携带 token、cookie、邮箱或账号 ID。

部署必须让区域网关先于 Next.js 接管 API，并保留 `PAX_BROWSER_REGIONS_ENABLED=true`
使 Next 代理在网关缺失时拒绝回退。旧 D1 数据需冻结写入、导入并核对两地记录，再切流；
不能同时运行两套注册权威。详细步骤见 Manager 的 `workers/region-directory/regional/README.md`。
本次 Console 修改不包含线上 DNS/证书切换或安卓客户端发布。

## Legacy Worker region bootstrap and edge routing

Production regional mode is runtime-configured with
`PAX_BROWSER_REGIONS_ENABLED=true` and
`PAX_REGION_PUBLIC_ORIGIN=https://paxworkspace.net`. `/api/region-config` is
no-store and publishes only the mode and canonical origin. RegionGate runs
inside QueryProvider before any AuthGate/account requests. Alternate Console
hostnames navigate to the canonical host while preserving path/query/hash.

The gate calls POST `/api/v1/region/bootstrap` with an empty JSON body to restore
existing users. Only new users see the region choice. Real no-store origin probes
run concurrently through `/api/v1/region/probe/us|hk`, with echoed random nonces;
unavailable regions are disabled. The fastest reachable region is recommended,
then the user confirms. No client region preference can override an existing
D1 assignment. Only a ready result mounts account components and `/me`.

REST and SSE continue through same-origin `/api/pax`; WebSockets use the same
origin after bootstrap. The Cloudflare Worker verifies Access plus its HttpOnly
route cookie and forwards to the fixed regional Manager. Browser code never reads
the cookies or chooses an API host from user input. The bootstrap result is
TanStack Query state, refreshed every 20 minutes and on stale focus; the signed
route cookie expires after one hour and the Worker can recover an existing
assignment from D1. Failures remain visible without switching regions.

When regional mode is enabled, the Next `/api/pax` fallback returns 503. The
active edge routes must be installed before enabling the Console flag. In legacy
mode the existing Next proxy and configured direct WebSocket behavior remain.
HTML/static assets use the common Console origin; business traffic is regional.
The production rollout also requires regional Manager read-only identity mode,
matching provisioning secrets, and a final legacy inventory reconciliation.
Machine tickets, paxd routing and automatic installer changes remain separate.

Validation: `NODE_OPTIONS=--no-experimental-webstorage pnpm exec vitest run`
avoids the Node 24.19 global webstorage/jsdom collision in existing tests.
`pnpm exec vitest run src/app/api/region-config --coverage
--coverage.include=src/app/api/region-config/route.ts` verifies the new backend
handler, which has 100% coverage. Region gate, recovery, probe failure and tunnel
selection have focused tests; lint, typecheck and production build are required.

## Image publication

The main branch image workflow builds the existing Dockerfile, verifies its
immutable GHCR digest and registers it in PAX Release. It does not deploy
production or inject runtime environment files into the image. See
[image-release.md](image-release.md) for credentials, failure recovery and
manual runs.

Release image registration can additionally authenticate to Cloudflare with the
per-repository `PAX_RELEASE_CF_CLIENT_ID` / `PAX_RELEASE_CF_CLIENT_SECRET` Actions
Secrets. They stay in publication steps and never enter the Console runtime or
browser bundle. See [image-release.md](image-release.md) for migration and checks.

## Regional paxl login approval

`/paxl-login.html` accepts a single `code` with optional explicit `region`, or
regional `us_code`/`hk_code` values. Duplicate or mixed parameters fail before
approval. With regional mode enabled, Console submits through the same-origin
`POST /api/v1/region/paxl-login/approve`; the Worker reads the existing assignment
and forwards only the home code with signed identity proof. An unavailable home
request is an error and never falls back to another region. The login route does
not provision accounts or add D1 state. Existing AuthGate/RegionGate handles
normal account bootstrap before approval.

Browser approval confirms identity only for the versioned CLI protocol. The CLI
pins one identity and region durably, commits there, saves the credential, then
acknowledges receipt. The page may close after confirmation; CLI completion is
separate. Explicit `admin=1&region=hk` displays the administrator destination and
requires administrator permission from the existing target Manager account.
Ordinary login cannot override the directory assignment. Regional parameters
fail closed on legacy Console; simple single-code legacy mode remains supported.

Roll out Worker and Console before regional Managers start requiring signed
proof, then release the new CLI after both Managers support `client_commit_v1`.
Cached old Console code must be refreshed. Validate with `vitest run
src/features/auth/paxl-login.test.ts
src/components/connect/paxl-login-page-client.test.tsx`, typecheck, lint and build.

## paxl 版本与远程升级

节点列表和节点高级设置展示 `metadata.paxl` 中最近一次实际可执行文件的观测；
离线时标注 last observed。升级先解析稳定版，再通过同源代理提交明确版本到
`POST /api/v1/user/{user_id}/nodes/{node_id}/paxl/upgrade`。继续复用 daemon command
查询接口；received 仅代表已接收，applied 表示替换后实际版本验证成功，不重启 paxd。

刷新、换浏览器或节点断线后的恢复依赖 Manager 记录的 `latest_daemon_commands`：
节点详情页展示最近一次 paxl 升级结果，进行中的升级会在弹窗里继续显示进度，不再使用
localStorage。服务端数据仍由 TanStack Query 管理。先部署对应 Manager 与 paxd，
再部署 Console。跨仓库浏览器 fixture 为 `scripts/paxl-upgrade-e2e.mjs`，
由 Manager 的 `TestPaxlBrowserUpgrade` 启动真实前端、API 与 paxd control runner。

## Paxl upgrade release lookup recovery

The upgrade dialog reads stable metadata through the same-origin regional proxy
`/api/pax/api/v1/public/artifacts/download`. The Worker must allow this exact
read route and retain identity and account-region checks. Worker error envelopes
use `error`; apiFetch maps known routing errors to actionable messages with HTTP
status and keeps Manager `message` errors. Unknown Worker details remain hidden.
A failed lookup displays a release-check failure and a read-only retry action.
Install stays disabled during lookup or after failure, including cached versions.

## Cronjob 会话来源

定时任务的 CRUD、调度、prompt/workspace 快照和原生会话绑定由 paxd SQLite 管理，
paxl 通过本地 Unix socket 操作。paxd 使用现有 ACP pool 创建或恢复会话，再通过
Manager 的节点鉴权接口 `POST /api/v1/node/agents/:agent_id/sessions/register` 登记
普通 Pax session。Manager 返回的 `session_id` 才用于 REST、URL 和历史查询。

Console 从普通 session 查询的 `metadata.origin` 读取 `kind=cronjob`、`cronjob_id`、
`run_id` 和任务名称快照，在最近会话和工作台展示来源标记。解析集中在
`features/sessions/session-origin.ts`，不新增前端调度器或独立会话状态。
来源 run 是创建该会话的第一次执行；reuse 模式的后续运行不会改写它。
paxd 先持久化消息，再经现有 E2EE 历史与实时事件通道同步，离线补登记后会出现在普通会话列表。
当前仅提供来源展示，任务管理使用 `paxl cron`。

Projects settings can include archived projects through Include archived. The
settings page and breadcrumb load the inclusive project list so archived project
links remain readable. Archived projects show a badge and disable project and
workspace-target mutations. Home continues to request active projects only;
project archive does not cascade to children, targets, or sessions. Project
archive and session archive are independent. The API currently has no project
restore operation.

Home workspace selection also offers enabled targets from other agents in the
same project on the selected agent's device. Deduplicate these paths against
current-agent targets and each other. Reuse is explicit, preserves the selected
agent, and passes only the directory, never the source agent's target ID. Reuse
does not implicitly save a new target or change the default workspace.

## Workspace 搜索

`/search?q=...&kind=...` 提供当前登录用户范围内的标题、消息正文和当前总结检索。
普通用户、管理员和 Preview as user 都可以使用；桌面 Sidebar、手机底部导航都有
Search 入口，桌面 Topbar 的快捷搜索用 GET 表单打开该页。

`src/features/api/workspace-search.ts` 保留原始命中搜索和来源读取；
`workspace-search-groups.ts` 负责 Console 按 session 分组的搜索和组内匹配分页。
两者通过既有 `apiFetch` 和 `userPath` 向同源 `/api/pax` 发送 search / search/read POST 请求。浏览器不直接
访问 ES，也不指定 owner。Manager 从登录态确定 owner，在 PG 再次验证原文权限。
Console 向 POST `/search` 显式发送 `group_by: "session"`，每页请求二十个组，
不是取二十条文档再在浏览器去重。响应保留空 `hits`，增加 `groups`：每组含不透明
`key`、当前 canonical session `title`（或独立来源标题）、可选 agent/session ID、最多三条按排名排序的
`matches` 和 `matches_has_more`。总结或独立来源组可能没有 session ID，不能从
summary subject 或组 key 推断。省略 grouping 时，原始搜索和 MCP 协议保持不变。
先部署 Manager 分组检索并完成索引迁移，再发布此 Console；分组投影尚不可用时返回
503，不以部分文档命中冒充完整组列表。

`workspace-search-results.ts` 仅在首页收到确切的迁移就绪 503 文案
`Grouped search requires the search index migration to finish` 时，自动发起不带
grouping 或 cursor 的原始搜索。界面明确显示独立命中，二十条表示二十条文档，
不冒充二十个 session。后续分页固定沿原始模式和 cursor 继续；分组续页失败不会
把分组 cursor 用于原始查询。其他服务错误、401/403、输入错误和版本冲突保持
既有处理。Try grouped search 或重新提交相同查询会清空分页与选中来源，从新的
分组首页重新尝试。此 Console 结果流使用独立缓存 key，原始 MCP 和组内分页不变。

组内更多匹配仍请求 POST `/search`，携带原始 query、kinds、session_ids、确切
`group_key` 和独立的原始命中 cursor，不发送 `group_by`。仅用户点击加载更多后
请求；第一页可能包含初始三条，按完整 ref（包括总结 revision 或消息 hash/规范化版本）
合并。权限过滤后的空页仍可能有 cursor；`matches_has_more` 只表示还有候选，不能据此
声称精确可见总数。组列表使用另一套 cursor。若返回 `pagination_limited: true` 且
没有后续 cursor，表示达到有界的组分页窗口，应提示缩小查询，不宣称已展示全部结果。

ES 是检索投影，PG 是消息、总结版本和引用快照的事实源。查询按 Unicode White_Space
拆词，忽略大小写去重，在同一个索引/当前对象内匹配，顺序不限；每个词可以在标题或
正文中按连续字面子串命中，支持中文单字和字面标点。匹配的不同词越多越靠前，全部
关键词命中优先于部分命中；同词数时比较 ASCII identifier 边界的命中词数，再按
最新时间排序。关键词使用同一个排序结果流，不额外发起关键词 fallback 请求，不调用模型或 embedding。
Manager 负责最多 16 个不同非空词和既有 256 字符的校验；Console 保留查询内部原始
空白，展示数量提示和输入错误，不自行拒绝词数以免 Unicode 大小写差异引入额外限制。

TanStack Query 保存组列表、组内匹配分页和原文读取结果，key 包括用户、查询、类型/
session 过滤、页大小和确切组 key 或完整来源引用、视图、分页参数；组与原始命中
cursor 不共享缓存 key。组查询进入时重新校验权限，原本禁用的展开查询启用时也会
重读 warm cache；完成进入校验前不显示旧缓存。URL 保存已提交的 query/kind；输入
草稿、卡片展开状态、来源阅读路径、first/last/full 视图和原文分页属于页面局部状态。
切换用户、查询或类型时重建选中来源。搜索片段、
正文、read receipt、cursor 不进入 Zustand 或 localStorage。同一查询再次提交会
重新检索；过期 cursor 需要重启分页，不能作为 Secretary 增量处理 checkpoint。
鉴权失败时隐藏缓存结果和已选原文；显式重启先清除选中来源，防止重置错误后在重新
鉴权期间挂载旧的原文缓存。

`src/components/search` 每组显示一张紧凑卡片：单行 canonical session 标题，下面最多
两行最佳命中的实际片段；右上角展开后，每条来源仅占一行，类型标签与正文并排并省略
溢出内容。数量只描述当前展示的匹配，不是全量总数。点击卡片预览最佳命中，点击展开行
读取该条确切来源。桌面采用结果加来源双栏；手机来源占满结果区，搜索控件暂时收起，
顶部为紧凑的返回和关闭操作，shell 及底部 Search 导航保留。未选中来源时只有结果栏，
占满内容区，不挂载右侧空占位；选中后桌面结果栏占 42%，来源栏使用剩余宽度，
关闭来源后恢复单栏。来源读取保留命中的 content_hash 或 summary revision；消息支持
展开、分页和前后文。版本变化时明确提示并允许读取当前版本。总结展示冻结的 coverage
与下层总结精确版本，点击可回到对应旧原文；失去权限或删除后不能依靠旧命中继续读取。
嵌套来源保留上一层确切 ref、视图、分页和滚动位置；返回逐层回到原总结，关闭回到原
结果列表并保留展开和滚动。切换另一条结果会建立新的阅读路径。组、匹配或原文读取的
401/403 隐藏所有旧搜索内容，重新验证后再展示。
高亮独立匹配各词、忽略大小写去重、优先处理长词并合并重叠区间，保留原始 Unicode
边界，以 React 文本节点呈现，不拼接查询正则或注入 HTML。拆词使用 Unicode
White_Space：NEL 是分隔符、BOM 是字面字符；浏览器大小写折叠仅用于展示，校验和
匹配以 Manager 为准。需要先部署配套 Manager 多词查询逻辑，再部署 Console 提示和
高亮更新，此查询变更不需要重建索引。打开完整 session 使用 canonical
Manager session_id，不推断 ACP/native session 身份。

消息来源的 Open session 链接同时携带 `message_id`，Home 在解析 session 和兼容旧
URL 时保留该 canonical 消息身份。已加载消息会按确切身份滚动、短暂高亮；相邻文本
segment 合并时保留目标边界，原有 message parts 仍按原规则拼装，长用户消息自动展开。
选择其他 session 后移除定位目标，session 类型命中仍保持普通打开行为。

如果目标 session 不在当前已加载或过滤后的 Home 列表，复用 `useUserSession` 经
沿用现有 session 权限的 canonical GET `/sessions/{session_id}` 直接解析 node/agent；
不扫描 session 列表，也不要求 agent 在线。已有 node/agent 的场景继续使用原 scoped
详情路由。响应的 session ID 和上下文必须准确，拒绝或删除显示 unavailable，临时
错误提供 Retry session，错误时不挂载别的 session 或显示被拒绝的缓存元数据。
需要先部署配套的 canonical metadata Manager 接口再部署 Console。

未加载的消息先通过有 owner 校验的 source read 读取当前位置，验证 PAX session、agent
及安全正整数 seq，再并行加载 `before_seq=seq+1` 最多 26 条和 `after_seq=seq` 最多
25 条历史，不循环扫描完整 session。该历史片段使用独立的、按身份隔离的 TanStack
缓存，支持向前/向后分页及 Back to latest，不把它混入最新历史缓存或交给 live turn
校准。目标缺失、跨 session/agent、无权限或读取失败时明确提示，不能把最新一页当成
成功定位；错误和重新鉴权期间隐藏缓存片段，退出后丢弃窗口缓存，再次进入重新校验。
切换目标或身份会取消旧请求；发送、排队或 steer 时回到最新，避免隐藏新回复；同一
session 的目标变化不重建运行时。跳转展示当前 canonical
消息；冻结版本的 summary evidence 继续在来源面板读取。

搜索页只读总结。生成和发布由 Secretary 经 Manager API/MCP 完成，不在搜索页启动
后台总结流水线。真实浏览器验收入口见 `scripts/search-smoke/README.md`，覆盖普通用户
权限、同源代理、中文子串、消息展开、总结溯源以及桌面和手机布局。

## Secretary 自动总结设置

`/settings/secretary` 为开启了 `secretary` 功能的账户提供设置入口。桌面位于专用 Settings 侧栏；
手机通过 Settings 目录进入。页面复用共享设置页标题和手机返回链接，不增加平行导航。
这里只选择一个已有且归当前用户所有的 agent，调用 `useAgents(userId, "owned")`，
不隐式创建 agent，也不在打开页面或选择 agent 时自动启用。离线的 owned agent
仍可保存配置，后台等待重新连接。

`src/features/api/secretary.ts` 经同源 `/api/pax` 调用用户范围内的 GET/PATCH
`/secretary` 和 POST `/secretary/run`。TanStack Query 按 user ID 保存持久配置及
运行状态。表单中的 agent 和开关只是草稿，点击 Save settings 后才发送
`agent_id`、`enabled`、`expected_revision`。关闭时允许用空 agent ID 清除失效选择。
Mutation 不乐观修改已保存状态；提交前取消旧 GET，成功后使用服务端响应。409 会
重新读取配置，要求用户检查最新 revision 后再保存。配置 revision 只表示设置变更，
队列进度等运行状态变化不能重置未提交的表单。
Agent 列表鉴权失败时隐藏旧的名称缓存。进度跳转仅滚动设置内容面板，不滚动固定的
Console shell，避免手机底部导航离开视口底边。

服务端可选 `execution_state` 进一步区分 queued、waiting、running、output_received、
needs_recovery、unknown 和 blocked，`blocked_reason` 只使用安全白名单枚举。
现有 Current status 卡展示保存输出、等待恢复、结果未知或需要重试的简短说明，
不回显新状态的原始执行错误。running 只表示持久 attempt 与有效租约，不宣称原生进程已确认运行。
关闭优先展示原有状态。新增连接等待使用 `state: waiting`、`execution_state: waiting`
及 `blocked_reason: connection_backoff`，固定说明后台将自动重试，不能显示为错误或正在运行。
连接重试耗尽使用 `state: error`、`execution_state: blocked` 及
`blocked_reason: connection_retries_exhausted`，固定说明连接失败并提供批量重试；
agent 不可用时操作仍禁用。没有重试次数或下次重试时间字段，前端不生成计数或倒计时。
普通 agent 不可用及旧响应省略新字段时沿用原有行为，不回显原始连接错误。

页面显示服务端的 disabled/idle/waiting/waiting_for_agent/processing/error、待处理会话数、
上次完成时间和有界安全错误。启用时每五秒刷新，关闭时每十五秒刷新。
仍在 processing 时，将错误明确描述为先前任务失败，说明其他会话仍在处理，
避免将历史错误误认为当前任务停止。
选中的 agent 失效或列表读取失败时仍允许关闭。Bulk retry unpaused tasks 只请求后台调度；
HTTP 接受请求不等于总结已完成。Agent 可用性、原文权限、实际模型调用、自动调度和不可变总结
发布均由 Manager 负责，浏览器不运行采集或生成循环，也不重启旧的本地实验流水线。

Bulk retry posts `{request_id}` through the existing user scope. Pending IDs
belong to the real authenticated `User.user_id` in a Zustand store persisted to
sessionStorage, independently of the `self` route alias. A timeout retains the
same ID for explicit retry and reload; only a matching validated acknowledgement
clears it. If storage is unavailable, the ID survives only in memory. Mutation
callbacks keep the original owner and ID so a late response cannot clear another
account's pending request. POST retries are never automatic.

HTTP 202 now returns `{request_id,state:accepted,accepted_at}`. The decoder also
recognizes legacy Secretary settings acknowledgements. A receipt never enters
the settings cache. Acceptance is displayed outside the settings-loading branch;
settings and task invalidation run independently and cannot turn an acknowledged
request into a failed submission. Bulk scheduling preserves paused, running,
and unknown executions; per-task controls remain responsible for restarts.

Rollout order: deploy Console first, then receipt-only Manager. Old Console may
interpret a receipt as settings. Full owner/request-ID deduplication and preserved
unknown executions require both deployments; legacy Manager ignores the new
request body and retains its previous behavior during the transition.

### 逐任务查看与控制

Manager may return `result_failed` after checking a durably correlated failure
or cancellation of the existing execution. Console displays a fixed failure
notice without treating it as a published result or an unknown outcome. The
check dispatches no model request; Manager owns any later bounded retry and
honors per-task pauses. The optional outcome remains compatible with older
Managers, and no raw runtime error is rendered.

`features/api/secretary-tasks.ts` 通过同源用户路径读取 GET `/secretary/tasks`、
GET `/secretary/tasks/:task_id`，并向 POST `/secretary/tasks/:task_id/actions` 提交动作。
`task_id` 是来源 session 的持久 source ID；batch 是固定输入，attempt 是实际执行，
三个身份在详情中分别展示。列表只含待处理任务，详情按 cursor 分页读取历史 attempts；
每页 20 条，用户展开或点击 More 才继续读取。列表和展开的详情每五秒检查持久状态。
TanStack Query 按用户及任务隔离数据，不保存原始 prompt、模型输出或 capability。
展开详情若返回鉴权失败或 404，整张卡隐藏旧的标题、来源、执行链接、历史及控制，
仅提供不可用提示和 Refresh tasks；暂时性 5xx 保留已读数据及重试提示。

每行提供来源 session、View execution、Check existing result、Retry this task 和
Pause future retries / Resume。执行链接仅使用后端明确提供且已鉴权的 session ID，
不能从 attempt ID 推导。Check 只检查并发布同一执行的已有结果，不调用新模型；UI
区分 recovered、still_unknown 与 result_invalid。已知模型连接错误显示固定
model_connection_failed 说明，其余错误代码按白名单解释，不回显原始错误。

每次控制提交当前 control revision、batch/attempt、retry epoch 和 settings revision。
POST 关闭自动重试；409、网络失败或丢失响应后重读任务、配置、进度及总结，不能盲目
重发。每个任务单独禁用自己的 pending 控件。有效 lease 时禁用 restart/check，仍可
暂停或恢复未来调度；pause 不取消当前执行。unknown、needs_recovery 或过期 running
的 restart 必须确认旧执行可能仍运行、产生重复工作，随后才发送 confirm_restart。
批量重试确认后仅请求后台调度，保留暂停、运行中和结果未知的执行；重启仍由逐任务
控制处理。逐任务动作不调用全局 `/secretary/run`。

手机沿用设置内容的滚动区域，任务卡片标题截断、动作自动换行且触控区域至少 44px；
详情 ID 使用共享 MonoId，历史在卡片内展开，不创建额外全局导航。

`scripts/secretary-smoke/run.mjs` 使用隔离测试 agent 验证真实设置请求、启用和关闭
后的刷新持久性、手机导航与布局，并恢复初始配置。它不 mock 请求，也不将配置保存
成功当作总结生成已完成；模型调用和固定来源版本的验证由 Manager acceptance 负责。

### 总结进度

`src/features/api/secretary-progress.ts` 通过 GET `/secretary/progress` 读取全局
统计和有界分页的会话行，使用按用户隔离的 TanStack infinite query。进度独立每三十
秒刷新，Secretary 关闭时也可以查看；它不改变配置 revision 或重置未保存的表单。
刷新替换已加载页面，显式刷新会丢弃旧 cursor；会话按 `source_id` 去重并采用最新行。
总会话数、已追平、部分处理、待处理使用服务端全量 `counts`，不能根据已加载页推算。
显示 `as_of`，并提示新消息或编辑会让总量、剩余量增加。

统计范围由 Manager 决定：当前 owner 可见、非空的 canonical 明文用户/assistant
消息；空会话、加密、归档/删除/不可访问、工具、reasoning 和 Secretary 自己的执行
会话均不计入。完成数来自成功提交的处理账本，包括明确无需新增或修改摘要的消息；
同一消息支持多份摘要也只计算一次，不用 coverage 行数推算进度。模型正在读取不
推进完成数。UI 显示 Partly processed，不声称有 LLM 阅读百分比。只有无未分组消息
且确有稳定 turn 分组时显示轮次，否则回退到消息数，不能猜测轮次。顶部概览提供跳转
到会话列表的入口；列表位于配置控件之后，展示源 agent、session 和准确剩余数。
进度读取失败单独重试，不影响配置保存。
公共 `apiFetch` 的十二秒期限覆盖请求和 JSON 正文读取；TanStack Query 提供的
AbortSignal 不会替代该期限，调用方取消仍立即传递。超时返回 TimeoutError，取消
返回 AbortError。进度超时后显示明确错误和 Refresh，不立即自动重试同一个慢查询；
原有每三十秒轮询保留。请求结束后清理定时器和取消监听。
Current status 中的 Queued 只是队列任务数；它与全量会话的剩余总结覆盖数不同。

Manager can return HTTP 503 with the exact message `Secretary progress is
updating. Please try again shortly.` while preparing current counts. The
overview and session list show an updating status and hide cached counts and
rows until a complete response arrives. This state preserves automatic polling
and manual refresh; other errors retain their existing error presentation.

Home、Resources/Monitor 和 agent 详情的会话列表额外过滤 source 为
`secretary_internal` 或保留前缀
`sess_secretary_` 的后台执行会话，旧列表缓存也遵守该规则。普通用户讨论 Secretary
的会话、直接与所选 Secretary agent 聊天的普通会话不受影响。per-agent query 的
select 投影覆盖旧缓存和实时缓存更新，不修改缓存中的原始元数据；有权限的明确
session URL 仍可读取后台会话进行诊断。

### 读取总结成果

开启了 `secretary` 功能的账户可以从 `/settings/secretary` 的 View summaries 进入
`/settings/secretary/summaries`，关闭自动总结后也保留已有成果的读取入口。
列表按当前版本发布时间倒序展示标题、预览、版本、时间及来源消息数，无需关键词。
底层统一 Node，第一版只支持 summary；列表按稳定 `summary_id` 保留独立成果，
同一个 session 的多份摘要不会合并成一项。可选 `node_type: summary` 与
`origin_source_id/origin_agent_id/origin_session_id/origin_session_title` 来自 Manager，
旧响应可以省略。`node_status: empty` 明确标记该版没有保留内容；缺失状态时不根据空正文猜测。
当前版本真实失效时，`node_status: stale` 显示 Source changed，保留仍有权限的正文；
它不等于空结果。历史版本不套用最新节点状态，源内容撤权仍由 Manager 拒绝读取。
列表展示整理归属 session 名称，详情只在返回真实 origin session ID 时
提供入口；不解析 subject ID、摘要 ID 或来源证据来猜测整理归属。整理归属用于展示与搜索分组，
不代表所有事实来源，也不授予权限。额外证据来源不会在浏览器中复制为新的搜索卡片。
`features/api/secretary-summaries.ts` 经同源代理调用用户范围内的 GET
`/secretary/summaries?limit=20&cursor=...`。该入口由 Manager 查询 PG 当前总结，
独立检查 owner 和当前来源权限，不要求管理员身份，不依赖 ES。
权限过滤后的空页若仍有 cursor，继续保留加载更多。cursor 过期要求显式刷新并从头
读取，不能自动重复请求旧 cursor。

选中总结后 URL 保存 `summary_id` 和确切 `revision`，刷新、分享链接及列表出现
新版时均保留选中的不可变版本。Version history 按需读取
GET `/secretary/summaries/:summary_id/revisions?limit=20&cursor=...`，返回与当前列表
相同的分页结构；历史记录按 summary ID 和 revision 去重，不推断版本连续，空页仍可继续。
历史缓存按用户及 summary ID 隔离，打开时重新检查权限；刷新失败隐藏旧页，续页失败允许
保留已加载的可读记录，401/403 则隐藏全部成果。失效 cursor 通过 Reload versions 从首页重读。
历史入口只列出 Manager 当前授权可读的版本，选择后仍经原文读取接口检查确切 revision。
详情复用 `/search/read` 的总结读取协议，使用安全
Markdown 渲染完整正文，展示结论、引文、冻结 coverage 以及下层总结版本引用。
摘要证据的 `view` 元数据可为 `head_tail`，表示 Secretary 初始提示只展示长用户消息的
首尾；这不是公开读取视图。原文 read/expand 请求仍只支持 `first`、`last`、`full`，
证据跳转保留确切原文版本引用，不把该元数据作为读取视图传递。
点击证据或来源消息，在共享 `SearchSourcePanel` 中读取确切正文版本；该读取成功后
才使用服务端返回的真实 session/message ID 提供工作台定位链接。内部 subject ID
不能当作 session ID。历史正文不可用时明确提示，不替换为当前正文。

列表、详情和来源由按用户及版本隔离的 TanStack Query 缓存持有；页面重新挂载时
等待权限读取完成后再展示旧缓存。401/403 隐藏列表、总结和来源缓存；一般详情错误
也隐藏旧正文并提供重试。手机在列表和详情之间切换，桌面使用双栏，长文本在独立
滚动区域内换行。未发布任何总结时说明结果将在发布后出现，并保留返回设置查看进度的入口。

### Secretary user control

`features/api/secretary-control.ts` owns the same-origin `/secretary/guidance`
and `/secretary/operations` contracts. TanStack Query stores guidance and
operation status; unsaved text, message selections and request identities stay
inside the open editor. User defaults apply across sessions, session guidance
refines those defaults, and one-time guidance belongs to a frozen operation.
Guidance writes use revisions, never automatically replace an unsaved draft,
and do not rerun history. Empty guidance clears that scope.

Task rows, session progress rows and summary details open a shared responsive
control dialog. Unstarted sessions can be completed manually while Secretary is
off, without first creating an automatic task. Unsaved session guidance requires
save or discard before preparing work. Preparing
pending or all messages freezes a bounded exact range before any model request.
Users can select complete messages, guide Secretary, write a summary and finish
that range without a model, or edit an existing summary with zero progress
change. Representative citations are selected separately from processed messages.
Manager validates ownership, source versions, summary baselines and replacement
fences; Console never derives progress from coverage counts. Active or unknown
work requires explicit replacement confirmation. Submit retries keep the same
request ID for the same payload; edits use a new identity. No mutation retries
automatically, and polling only reads an operation's status. Published results
invalidate task, progress and summary queries without navigating away.

## Summary 开发者检查页

`/admin/summaries` 提供无需关键词的当前总结列表，以及按 summary ID 和可选 revision
直接读取的开发者入口。桌面 Sidebar 仅在有效管理员视图下显示 Summary developer；
手机沿用 Customers 底部入口，在管理员页面的共享导航中切换，不增加底部栏数量。
`SummaryBrowserAccess` 在查询组件挂载之前使用 `canSeeAdminFeatures` 检查身份；
普通用户和 Preview as user 不挂载列表或详情查询，切换后立即卸载受保护内容。

`features/api/developer-summaries.ts` 统一向同源 `/api/pax` 请求 GET
`/api/v1/user/self/developer/summaries` 和 `/developer/summaries/:summary_id`。
Manager 独立检查当前用户为管理员，并且只返回该管理员自己仍有权读取的总结。
此入口不扩大跨用户原文或总结权限，也不依赖 ES。列表仅包含当前版本，按 ID 分页；
页面默认请求最多 20 个候选，权限过滤后可见行数可能更少。空页仍可能带有
`next_cursor`，页面必须保留 Load more。显式刷新
清空选中详情并从第一页重新开始，不能复用旧 cursor 链。

TanStack Query 按当前管理员 ID 隔离列表缓存，详情 key 额外包括 summary ID 和
确切 revision。选择项、直接读取输入和展开的原文面板只属于页面局部状态，不写入
Zustand 或浏览器存储。列表、详情或嵌套原文读取返回 401/403 时隐藏全部缓存列表和
总结，并关闭来源面板，显式刷新后重新读取。共享 `SearchSourcePanel` 的可选
`onAccessDenied` 回调仅由开发者页接入，普通搜索页保留既有来源错误和关闭行为。
其他读取失败时隐藏旧缓存正文；历史版本不存在或来源
不可访问时显示 unavailable，不以当前正文代替请求的旧版本。详情复用搜索页的
`SummaryContent` 和 `SearchSourcePanel`，展示正文、claims、冻结 coverage 和下层
总结版本，并保留消息 hash。Raw JSON 直接呈现 Manager 返回的数据，以 React 文本
节点渲染，不解释 HTML。页面只读，不触发总结生成或修改 Secretary 配置。

## Docker desktop keyboard and local input methods

Docker takeover keeps the noVNC canvas for direct keys, shortcuts and pointer
input. A local text field supports browser/OS composition: candidate updates stay
local; Send text transmits the exact UTF-8 string through a transient Docker view
text command. It does not convert Unicode to X11 keycodes or simulated IME keys.
Newlines and tabs are pasted as text, not Enter/Tab key actions. The 2000-character
draft lives only in component state, is consumed before sending and removed on
disconnect/unmount. A pending send disables edits and duplicate submission.

VNCChannel drains earlier pointer/focus input before the paste. The text command
shares the active VNC connection's owner and sequence fence; an ambiguous failure
closes the stream without replay. Text never enters ACP history or persistent
client state. The fixed Docker helper owns a temporary UTF-8 clipboard, checks
remote window focus, dispatches one paste and releases clipboard ownership.
A transport ACK does not prove the target webpage accepted the value.

Deploy Console, paxd and the Docker runtime together. The runtime uses client-side
lock-key state (-skip_lockkeys), startup/exit key clearing, UTF-8 and CJK fonts.
Interactive connection clears stale modifiers; ordinary previews do not. Old
nodes surface an update/reconnect error rather than falling back to Unicode
keystrokes. Docker changes require image rebuild/recreation; reconnecting Native
Chrome MCP does not update the Docker image.

The Docker viewer offers Open in new page at `/nodes/{nodeId}/browser`, reusing
AuthGate and node-scoped APIs without credentials in the URL. Navigation starts
in preview; opening from an embedded viewer releases that viewer. The standalone
page owns useConsoleViewport without the app sidebar or bottom navigation. Its
remote desktop fits a bounded flex region; local text/toolbar scrolling stays
separate. A bubble-phase, non-passive wheel guard on the interactive frame stops
letterbox events from scrolling chat, while noVNC handles canvas wheel first.
Only the interactive frame has touch-action:none; previews and text fields retain
normal browser gestures. Text entry starts collapsed on the standalone page.

The connection-time modifier reset emits only remote key-up events; it does not
unify Mac/Windows layouts or toggle CapsLock. noVNC's platform handling remains
responsible for direct keys and shortcuts. Phone users can watch preview without
keyboard capture, use two-finger remote scrolling when controlling, and compose
with their local soft keyboard through Type text. Mobile viewport/touch tests do
not establish physical iOS/Android/Windows keyboard compatibility.

### Artifact audio/video preview

The shared artifact renderer uses MIT-licensed Media Chrome React controls for
audio/video in embedded and standalone previews, styled with the Console theme.
Media MIME types and common file extensions select native stream renderers,
including generic download hints from older Managers. Existing MIME precedence
is preserved for misleading filenames.

Media sources use the permission-checked signed URL directly. The browser
handles HTTP Range requests to object storage, without a JavaScript fetch or a
whole-file Blob allocation. The 25 MiB Blob limit continues to apply to image,
PDF, and HTML previews; audio/video have no whole-file preview size limit.
The media element uses preload="metadata" and no crossorigin attribute; it
needs no Manager cookies or Authorization header at the storage origin.

All preview loaders retain the existing content API's expires_at. Active media
previews renew expiring links through the same authenticated Manager endpoint
and preserve position, volume, mute, speed, and paused state across URL changes.
Renewal is bounded, deduplicated, and suspended for collapsed previews. A failed
renewal offers retry and download guidance. No new endpoint or auth mechanism
is introduced; object storage remains private.

Collapse (including switching to a sibling preview) pauses playback. Artifact
fullscreen preserves playback state, while closing and reopening starts a fresh
preview without autoplay. This uses Range playback of original media files;
it does not add HLS packaging, transcoding, or adaptive quality selection.

## 语音输入（流式听写）

会话输入框和首页新建会话的输入框都有 Mic 按钮，把语音实时转成文字写进草稿，说话过程中文字逐步出现并在原处修正，结束后不会自动发送。两个输入框共用 `useComposerDictation`，行为一致。

- 可用性由服务端决定：workbench 和首页用 `useVoiceConfig` 读取区域 Manager 的
  `GET /api/v1/user/self/voice/config`，`enabled: true` 时才显示按钮。每个 Manager
  实例用 `VOICE_PROVIDER` 选择服务商（美国 OpenAI，香港 Qwen），`VOICE_ADMIN_ONLY`
  默认只对管理员开放。没有这个接口的 Manager 等同于关闭。加密会话中按钮禁用。
- 链路：麦克风 → AudioWorklet 采集 → `PcmResampler` 转成服务商采样率的 `pcm_s16le`
  → WebSocket `/api/v1/user/self/voice/stream` → Manager 转发给服务商。WebSocket 地址
  由 `browserWebSocketUrl` 解析，和 agent tunnel 使用同一条区域 WebSocket origin 链；
  Next route handler 不能代理 WebSocket。
- 协议：客户端先发 `start`（热词 + 最近对话作为识别提示），然后发约 100ms 一帧的
  二进制 PCM，最后发 `stop`；服务端回 `ready`（采样率）、`transcript {final, partial}`、
  `done` 或 `error`。每个 transcript 都是整段快照，前端整段替换，不做增量拼接。
- 状态归属：识别文字直接写入 Zustand `composerDrafts[draftKey]`，插在开始听写时的
  光标或选区位置；听写状态在 composer 内的 `useVoiceDictation`；音量走外部 store 加
  `useSyncExternalStore`，只刷新音量条，不重渲染 composer。
- 听写期间输入框只读。Esc 或停止按钮只停止录音，不发送。录音中点发送（或排队）或按
  Enter，会先停止录音，等最终结果写进草稿后再自动发送；识别失败时不发送，保留已识别的
  文字并显示内联错误。steer 在听写期间禁用。切换草稿或进入加密会话会取消听写，且不会
  发送。听写结束时不会把焦点放回输入框，避免手机弹出键盘。
- 麦克风选择：设置里的“Voice input”页面，按设备保存在 localStorage（`microphone-preference.ts`）。默认“Keep music playing”：关闭回声消除、降噪、自动增益，Android 不会把蓝牙耳机切到通话模式，音乐不中断，用手机自带麦克风。“Headset microphone”：打开这些处理，使用耳机麦克风，但音乐会被打断。每次开始听写时读取。
- 识别提示：`buildVoiceHints(timeline)` 从时间线提取文件名、标识符、反引号里的代码和
  最近 8 条消息。workbench 通过稳定的 getter 提供，开始听写时才计算。
- 模块：`src/features/voice/`（microphone、pcm、voice-protocol、voice-session、
  voice-hints、use-voice-dictation、use-composer-dictation、use-voice-config、
  voice-url）和
  `src/components/sessions/composer-voice-control.tsx`。React 组件不直接构造
  WebSocket 帧或处理音频数据。

## 控制台中英文界面

登录后的控制台支持英语与简体中文。桌面和移动端均从右上角用户菜单的
“语言”分组选择 English 或简体中文；选项用勾选标明当前语言，点击后立即
切换并关闭菜单。顶栏不再单独显示语言控件。
`features/i18n/locale-store.ts` 以独立 Zustand store 保存当前界面语言；
浏览器 localStorage 的 `pax-console-locale` 仅保存显式选择，首次访问按
浏览器语言优先级匹配，所有 `zh-*` 语言归为简体中文，其他语言回退英语。
服务端与 hydration 首次渲染统一使用英语，`LocaleProvider` 在挂载后恢复
浏览器偏好并同步 `html.lang`；禁用存储时仍可在当前页面切换，多标签页
通过 storage 事件同步。语言偏好不写入服务端，也不放入 TanStack Query。

组件通过 `useI18n()` 订阅语言，以英语源文案为键读取 `messages` 分域词典，
动态文本使用命名参数插值；未知文案原样回退。语言切换只触发正常 React
更新，不重挂载会话、不修改 DOM 文本。API 协议枚举、标识符、文件路径、
用户和智能体消息、文件正文以及远端原始错误不做自动翻译。界面配置与状态
标签在显示时翻译，memo/callback 使用 `t` 时需包含相应依赖。公开介绍页
`/overview` 与 `/zh/overview` 保留独立语言路由。

## Connection onboarding destination

The connected-agent “Start a conversation” link opens `/?agentId=...`.
Home initializes its composer agent selection from this parameter and retains
the normal session rail. If the agent is unavailable in the inventory, Home
uses its existing default-agent fallback.

Desktop Home session-list collapse uses `useConsoleStore().sessionRailCollapsed`,
independent of global navigation `sidebarCollapsed`. The rail uses an explicit
width in a flex layout; collapsing it frees the chat width and leaves an expand
button in the chat pane. Mobile continues to use its existing drawer controls.
