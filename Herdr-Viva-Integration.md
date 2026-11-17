# Herdr → Viva：#191 接口与切换规格

Status: **三项公开契约 Accepted；实现／渠道／验收的当前核对见 §22（#203）**。#191 已 closed，不等于全部验收 PASS；§1–19 保留各轮规格与证据快照，其中 open／待合并用语不作当前状态。Haisu 在本会话明确确认“那么3个裁决都确定了”：§4A 命令分组、§4B 按其修订自动接续旧 session 后关闭旧版、§4C 未安全接通的操作拒绝且不绕旧工作台。此批准解除这三项契约的规格待批准状态，不等于具体 Rust 接口已验证或本单完成。2026-10-31；实施 issue [#191](https://github.com/zuohaisu/viva/issues/191)，父任务 [#187](https://github.com/zuohaisu/viva/issues/187)。路线本身已批准；本页不重新申请“是否使用 Herdr 源码”，本页记录已确认契约及其实施/验收边界。架构边界仍见 [[ADR-0011]]、[[ADR-0012]]、[[ADR-0007]]；当前阶段见 [[Roadmap]]。

## 1. 已确认的起点，不回写历史

- 代码基线：Viva `9935ebbd5f0b20fbf2d9e82bb798106929f94261`；原 worktree `/Users/zuohaisu/orca/workspaces/viva/herdr`，任务分支 `agent/feat-herdr-viva-integration`。初始接口核对轮尚无仓库文件修改；后续实现见 §8。
- A（#190）已由 owner 于 2026-10-31 关闭。#193 / #194 / #195 均 MERGED；#195 merge 为 `9935ebb`，[对应 main CI](https://github.com/zuohaisu/viva/actions/runs/41150877718) success。旧“#190 尚未关闭、不能推进 B”的记录被这些事实取代。#195 正文本身仍注明该 disposition 不单独关闭 A/放行 B；此处依据是 owner 后续关闭 A，并在本会话要求于原 worktree 推进 #191，不是代理仅凭切片合并自动解除前置。
- #195 的 owner disposition 是保留媒体与 objc2，依据上游发布者声明接受记录中的风险；不是合格法律意见，也不授权代理继续要求替换素材。B 仍须核对实际发行组合与随包义务。
- 原始 Herdr 来源 `e35f3937b0efe40ec0dab675709c68e1d8e8c9e6`，导入 subtree `98b3f4ed3ae4c238f3267fb22c5920256571e308`；原始 binary / PTY / notices 证据仍在 `research/herdr-190/`。B 的修改不得把该历史证据改写成新集成产物的证据。
- 原始 UI 人工视觉仍 `HUMAN_VISUAL_REVIEW_PENDING`；owner 关闭 A 不等于人工视觉 PASS。#191 的实际安装和人工 UI 是本单独立验收门。

## 2. 初始规格轮只读核对到的接口（历史基线）

本表是开始 B 之前的代码形状，不是当前 main；后续实现见 §8–19，当前映射见 [[Transition-Record]] §5.1。

| 当前代码 | 实际职责 | B 的最小接点 |
| --- | --- | --- |
| `crates/viva/src/main.rs::run/cmd_workbench` | 无参数和 `workbench` 进入旧 renderer；`open` 先注册 workspace 再开旧 UI | 最终只把工作台路径改为直接编译的 Herdr 客户端；不调用外部 Herdr 可执行文件、不重写 UI |
| `crates/viva/src/server/mod.rs::Host/Shared/dispatch` | Viva store、grant gate、任务执行、旧 PTY registry 与旧 scene tree 耦合 | 复用领域操作；不得为方便把旧 Host 与 Herdr server 同时启动为两个拥有执行的宿主 |
| `crates/viva/src/authority/mod.rs::AuthorityEngine` | grants、委派约束、worker credentials 与拒绝 ledger | 真正效果发生前校验；无授权不 spawn、不输入、不 stop；每个拒绝留证据 |
| `crates/viva/src/foundation/envelope.rs::ChannelRegistry` | host 签发 channel、绑定来源角色、校验伪造角色 | 来源从 host 绑定取，不从 pane metadata、环境变量或 caller 自报取 |
| `crates/viva/src/tasks/mod.rs::begin_execution/confirm_launch/record_exit` | 分离 intent、真实启动确认、进程退出；幂等、保留归属 | Herdr spawn/exit 事件连接现有方法，不另建 Task/Execution 状态源 |
| `crates/viva/src/foundation/records.rs::AttributionSnapshot/LaunchSpec` | 固定 member/role/model/tools/task/location/grant | 保留现有权威记录；pane 只持关联引用 |
| `upstream/herdr/src/main.rs`、`server/headless/`、`pty/` | 原生 UI、后台宿主、PTY 与交互 | 提取可调用入口及明确的领域 adapter 接点；保留原有键鼠、VT、分屏和 detach/attach |
| `upstream/herdr/src/api/server.rs` | JSON API，可直接 stop/wait/prompt，并转发到 app | 必须连同 client-shell endpoint、pane attach、自动动作一起纳入授权，不能只检查新加的 `viva dispatch` |
| `upstream/herdr/src/server/headless/endpoint_requests.rs` | 独立 client-shell 命令入口，有 boot-id 检查 | 保留过期 boot 拒绝；在效果前走同一个 Viva admission gate |
| `upstream/herdr/src/session.rs`、`server/socket_paths.rs` | `HERDR_SESSION`、`HERDR_SOCKET_PATH`、`HERDR_CLIENT_SOCKET_PATH` 和 Herdr config 路径 | Viva 运行必须使用自有 namespace，不继承这些变量去连接用户 Herdr |
| `crates/viva/src/redaction/` | streaming 与结构化脱敏 | 接到所有新增持久化出口，而不改变交互 PTY 原字节 |

重要缺口：现有 Viva socket gate 对无 member/grant 的 same-UID 请求允许 owner 路径；只复制这段代码，不能证明 worker 无法通过省略字段冒充 Haisu。必须验证 host 绑定来源如何到达每个 ingress。普通同 UID 进程并非操作系统隔离沙箱；本单不能声称可以抵御任意同 UID 恶意进程读取 owner 文件。不得用这一限制掩盖受监督 worker 的来源丢失。

## 3. 建议的最小组合（不是已实现能力）

**一个安装的 `viva`，一个新 runtime owner，一套领域事实。** Root Viva 的 domain library 保留；Herdr 的原生 UI/VT/PTY/server 直接编入产品。不新增常驻代理 daemon，不用外部 `herdr` CLI 做 wrapper，不永久保留旧工作台 fallback。

依赖方向建议：`viva binary → Viva domain library + imported Herdr runtime library`。为避免 Herdr → Viva → Herdr 循环依赖，由 Viva composition root 实现窄的领域 adapter，传给 Herdr runtime。具体 Rust 签名随实现验证，不宣称现有 crate 已能按这个图链接；Cargo workspace、root patch、资源路径和工具链必须通过真实构建验证。

需要的 glue 及其真实缺口：

1. **runtime domain adapter**：已检查现有 Core registries 与 Herdr app/API；缺的是同一真实进程生命周期中的授权、intent、launch confirmation、exit 连接，不是缺另一套 PTY 或调度框架。
2. **runtime/pane binding**：保存 runtime incarnation + namespace/session + pane locator + Viva execution reference；仅作关联，SQLite 的 Execution 才是权威。pane id 可跨宿主重用，不能单独当 execution id。
3. **入口与存储路径适配**：统一命令路由，隔离 Herdr 路径、更新源与旧 server；不迁移无关长期资产。

### 效果边界

- dispatch：验证真实 caller channel、live grant、principal/task/mode/委派边界和 pause → 建立幂等 intent、捕获 attribution → Herdr spawn → 记录真实 PID/start marker、pane binding 与 LaunchSpec；spawn 不确定则 unresolved，不伪报成功。
- 输入/prompt/stop/编排：从真实目标 binding 解析 task/execution；校验当前授权后才触碰 PTY。不得靠调用者给的 task id 让跨任务目标通过。拒绝、撤销、过期、错误 principal、扩大子权限、伪装 user、未知方法均须有负向证据。
- 退出/关闭：只记进程事实；不由 exit 0、检测 done、pane close 或断开客户端关闭 Task。stop graceful-first，确认 reap，只作用于宿主拥有且 identity 未变化的进程树。
- detach：只断开 client，已运行执行继续。pause：不接新 dispatch/maintenance，已有执行不停；resume 不重跑旧执行。
- 状态：屏幕/进程检测仍可展示，明确 auxiliary/unverified；受控 agent report 与 Task 结果保留来源，不互相覆盖。
- 持久化：原始 PTY 字节用于交互；日志、API audit、brief、恢复文件和任何新增历史写入需使用既有 redaction。默认关闭未接脱敏的磁盘屏幕历史；不修改用户历史原件。
- API 与私有协议：授权覆盖 JSON API、client-shell commands、pane attach/input、hooks、custom commands 等实际副作用入口；保留已有 endpoint codec 固定契约，需要新字段则新增协商能力/方法，不改旧 codec 的意义。未被安全接通的成员入口 fail closed。

## 4. 已批准的三项公开契约

### A. 命令冲突：Viva 领域命令保持原名，新增底座命令显式分组

- `viva`、`viva workbench`：只有新 Herdr 源码工作台路径；`viva open <path>` 保留 Viva workspace 注册语义，然后进入该工作台。
- `viva dispatch/grant/create-task/create-project/status/result/stop-terminal/pause/resume/agent/events` 保留 Viva 领域含义，不让 Herdr 同名 parser 抢走。现有 Pi/工具调用用真实 binary 做回归。
- `viva server/start/shutdown/server-restart` 管新统一 runtime；不隐式启动旧 Host。
- Herdr 专有 pane/tab/layout/session 与底座诊断命令放到 **`viva runtime …`**；成员调用仍经过同一授权，不成为低层 bypass。不是承诺转发每个 Herdr 命令；先按 ingress 清单决定可安全公开的集合，其余明确拒绝/未支持。
- `viva update` 仅用现有 Viva GitHub/npm 稳定通道。关闭 Herdr 自更新、远端检测 manifest 自动刷新与指向 Herdr 发布服务的产品动作。保留本地 bundled 检测；不自动安装上游插件。
- 删除旧 renderer 可达入口；旧 layout/terminal 代码中仍被领域/数据读取使用的部分须逐项标明保留原因与退役条件，不以藏一个 `--legacy` 永久双底座。

### B. 升级启动自动接续旧 session，并退役旧宿主（Haisu 已明确要求）

**2026-10-31 supersession**：原提案“发现旧活 server 就拒绝启动、要求用户先手动关闭、不承诺跨底座热迁移”被 Haisu 明确否决。原话：“我要求viva如果升级了安装了新版，并且启动了新版，应该想尽一切办法继承旧版的session，并且将旧版关掉。”当时只确认此项产品要求，而非实现或无损兼容证明；随后 Haisu 又明确确认三项裁决全部确定，因此 §4A/§4C 也已批准。

- 用户正常路径是：安装新版 → 启动新版 `viva` → 自动发现并接续旧版 session → 交接完成后自动关闭旧宿主，不要求用户先逐个结束任务或手动搬现场。跨旧 Viva→新 Herdr 底座的兼容交接属于 #191 必须研究、实现和实测的范围，不能预先排除。
- 优先复用已有 Viva/Herdr live handoff、PTY/fd 转移及原生会话恢复能力，尽力保持正在运行的进程、交互现场、布局、cwd、scrollback、agent 原生 session、执行归属及授权。具体可保真字段必须通过兼容测试确认，不宣称任意旧版都能无中断接管。
- 不能活转移时，尝试有证据的原生 session resume/状态恢复；明确标记实际中断、替代的新进程和不可恢复字段。resume 不是重放原始命令：不能自动重复有副作用的命令、重跑完成任务或扩大 grant。恢复后仍保留真实 Execution 历史和新旧关联，不伪造 PID 连续性。
- 交接按可恢复的阶段推进：识别属于此 VIVA_HOME 的真实旧宿主 → 兼容性与权限校验/一致性备份 → 转移或恢复 → 验证新宿主接管和客户端可用 → 旧宿主释放资源并退出，确认退出且不杀掉已转移的子进程。短暂交接重叠不能形成两个主动执行同一任务的 owner。
- 失败是**交接失败**，不是正常升级流程中的“请先手动停旧版”。接管尚未验证时，不为关闭旧版而销毁唯一活会话；尽可能回滚/保留旧宿主继续服务，保留备份与可重试记录，明确失败原因及确需用户决定的动作，不假报成功、不偷偷丢 session。
- `VIVA_HOME` 与 database/config/members/tasks/history 保全；转换前一致性备份并验证 integrity、来源/schema/hash 与归属。新状态/socket namespace 的具体路径仍为待验证实现选择；未知身份、symlink/异常文件、并发升级、Unix socket 长度与私有权限均须测试。
- `HERDR_*` 外部 socket/session 覆盖不导入 Viva；其他产品的 Herdr server/session 不接管、不停止。该需求约束产品升级行为，不等于授权开发 agent 现在操作用户的真实 session；开发只用任务自建 fixture 验证。

### C. 未明确接通的入口：安全拒绝，不回退旧底座

**已批准含义**：AI 成员发起的新操作若还不能验证“谁发起、操作哪个任务、是否获授权”，明确拒绝该操作并留审计；不偷偷交给旧工作台绕过检查。不是因此拒绝整个新版启动，也不阻止 §4B 尽力接续旧 session；会话接续与接续后的新操作授权分别验证。

首轮不扩充 Agent 矩阵、插件市场、cloud、自动调度、自模型演化或新的主题平台；保留原生渲染/输入交互。不把排除平台（Windows/Linux 发行）写成已支持。既有 memory/knowledge/skills/workflows/data 等领域 CLI 不在“为省事删除”的范围，必须继续可用或逐项报告真实阻塞。SSH 已有能力需盘点：不得绕过远端授权，也不得静默退回旧 runtime；无法接通的具体模式先明确未支持，涉及既有公开行为删改时再交 owner 决定。

## 5. 实施与验收顺序（同一 #191，可多个 PR）

1. §4 三项契约已批准；建立可执行 ingress/action/authority 测试表；选择性的接口 signature 通过编译和实际调用再固定。
2. 原生库入口与 domain adapter：先在全新私有 HOME/VIVA_HOME、自建 named runtime 中构建并验证 attribution / grant / real spawn+exit；未完成 admission coverage 前不切默认入口、不交安装使用。
3. 补齐日志、所有权、detach/attach、pause/resume、旧→新兼容交接、原生 resume 降级、交接失败回滚及备份/恢复测试；成功后新 runtime 是唯一 owner，旧宿主自动退出。把 Root CLI / Pi / acceptance-tool 的现有契约用新真实 binary 重跑。
4. 最后切默认工作台，退役旧入口；root CI 构建并实际测试新 runtime，另跑 nested Herdr suite/maintenance，而不是只靠旧 root suite。保留原 skipped/manual-profile 与下载/SDK 失败，不删测试制造通过。
5. 打包/安装/更新：真实源码编译 → 同一产物打包 → 实际安装脚本 → 安装后 PATH/binary/server 指纹 → 新底座交互与授权。独立 QA、owner 合并与 main CI 为分别的 evidence states。

### 必须覆盖的场景

| 范围 | 通过证据 | 失败/未验必须如何处理 |
| --- | --- | --- |
| 两成员/两任务的真实执行 | execution/LaunchSpec/intent、绑定的真实 PID/start marker、输出和退出；切换当前成员不改历史 | 无真实 spawn 不能算归属集成 PASS |
| 身份与授权 | 每个 ingress 的缺 grant、撤销/过期、错 principal/跨 task、扩大 child、worker 伪造 user/省略来源、未知动作；无副作用且有脱敏 audit | 只过新 CLI 正向场景不够；阻止默认切换 |
| 幂等/不确定启动 | 重试不重复 spawn；spawn 失败和确认前中断为 unresolved | 不以 pane 已显示算启动确认 |
| 生命周期 | 同/双客户端 attach、分屏、输入/Unicode、键鼠/resize/滚动、detach PID 不变；定向 stop+reap 不伤邻居；pause 不误停 | 原始 A 证据不能冒充本轮新 binary |
| 升级接续与冲突 | 活旧 server→新 runtime；活进程/PTY 转移或真实原生 resume、布局/历史/归属与授权；接管确认后旧宿主退出；用户 Herdr / overrides / 身份不明 / 并发升级 / 不可写路径；备份及失败回滚 | 不用单纯拒绝旧宿主代替正常升级；不能活转移则据实标记降级，禁止盲目重放；接管失败保护唯一活会话，不假报成功；只自建 fixture |
| 脱敏 | 分块 secret、audit、日志、恢复文件、错误路径 | 原字节交互与落盘分别检验；不能只 grep 一个最终日志 |
| 新产物与工具调用 | 真实 `viva` CLI、Pi extension/host、help/version、release archive 与安装器验收 | stub、同版本号和绿色旧 CI 均不证明新底座 |

## 6. 初始规格轮的构建、通告与实际安装缺口（历史基线）

以下是当时的差距清单，不代表当前 workflow 仍只构建旧根 workspace；现行实现与剩余包义务见 §22。

读到的 `.github/workflows/release.yml` 只执行 root `cargo build`，包内只复制 Viva LICENSE/README/Pi；当前 `.github/workflows/ci.yml` root suites 加 source inventory，不构建 nested Herdr。这两条都必须改，不能以现有绿色 CI 放行 B。

- 工具链及 native build 必须覆盖 Herdr 的 Rust/Zig/Ghostty 实际组合；不改既定 pins 来掩盖失败。macOS arm64 / Intel 分别记录构建与执行所在架构，Rosetta 不称原生 Intel 实机验证；不得代表用户接受 Windows SDK 协议。
- 最终 tar/npm platform payload 随附适用完整许可证、NOTICE/版权、源码/提供义务与修改声明；检查 archive 实际内容及依赖组合。#190 的 155 包/111 notices 是未修改原目标基线，不是 B 加入依赖后的完整 SBOM。修改的 Apache 源文件带明确变更声明；原 notices 与 provenance 不重写。
- A 的 inventory/source-tree invariant 应保留为固定历史对象校验，同时新增 B 的 derived-tree/修改清单，不能把原 `98b3f4e` 期待值改成新树就声称原样。
- 实际安装链已核对 README “Self-hosted test install”、`packaging/npm/README.md` 与 [#172](https://github.com/zuohaisu/viva/issues/172)。#172 是已有 README 实现合入、真实 Tailscale 部署未验，不重新派文档实现，也不自动获得远端部署权限。
- #172 的测试站与 `viva update` 稳定通道继续分开。Mac 使用真实 `install.sh`，不是直接运行 checkout binary；包需与正式 packaging 共用相同完整 payload 规则。记录系统/架构、来源 commit、archive/binary hash、安装命令和目标路径、`command -v`、新 server 身份及实际工作台。
- 在 owner 授权的站点/设备上安装测试，不自行覆盖 `~/.local/viva-test` 中其他任务安装，不操作既有 server。缺地址、设备或权限就记录准确 pending。人工 UI 必须由 Haisu 确认；开发 PTY/投影不是人工视觉。
- 不改任何版本、不 tag、不发布、不合并自己的 PR；正式 release 仍需 Haisu 指定具体版本的单次授权。本规格不要求先发正式版才能开始隔离的候选安装验收。

## 7. 初始接口核对证据与后续批准

初始规格核对轮仅做 GitHub/Wiki/本地源码与安装链只读核对，并发布此提案；没有代码实现、构建、测试、安装、server 操作、数据迁移或 UI PASS。#191 所有实现/验收仍开放。

**裁决收口**：Haisu 已明确确认 §4 三项裁决全部确定。命令分组保持 Viva 领域语义；升级自动尽力接续旧 session，确认接管后关闭旧版；未安全接通的操作拒绝且不借旧工作台绕过授权。原拒绝自动切换提案及三项契约待批准状态均被取代，历史出处保留在 Git/issue。按 §5 在原 worktree 进入正式实施，不再为相同三项裁决重复请求批准；新发现的实质范围或语义变更仍需另行确认。实现、实际安装、独立 QA、owner 合并、main CI 及人工 UI 仍分别待完成；本次不授权代理操作用户活会话、合并或发布。

## 8. 首段实现：启动时接续现有 Viva 宿主（PR #196，未完成整单）

[PR #196](https://github.com/zuohaisu/viva/pull/196)，head `4a7d8fb8e54c816c289935f42599e08c521ef025`，原 worktree / 原任务分支继续；没有修改导入的 Herdr 源码，也没有切换默认工作台到 Herdr。此段补现有运行时的启动交接缺口，不是继续重写旧 TUI：

- 复用 `restart_server` 的真实 live handoff，给 Ping 增加启动时捕获的 executable SHA-256 / runtime 身份；工作台启动发现 binary 不同或旧宿主缺 hash 时尝试交接并核对新宿主 hash。包版本号/可被替换的文件路径不充当运行中版本证据。
- 复用 store 已使用的 OS flock 原语串行化并发启动；普通 status/control 调用不隐式升级，远端连接不拿本机 binary 升级远端。这个 glue 填的是“能连接就一直附着旧后台”的具体缺口，不另造 server/PTY。
- 固定 `9935ebb` 的真实 binary 上复现：启动仍附着旧后台，不换 host。候选 binary 的双客户端交接、同 generation 重连、server 可执行路径被原子替换三场景均有真实运行证据；检查每个 client 通过 startup gate，原 terminal ID、shell PID 和收发仍成立，交接场景的旧宿主退出。证据在 `research/herdr-191/startup/`，不能升级成跨底座接管证明。
- 本地 fmt/clippy/build、25 项审计、24 项 acceptance tools 通过。完整默认并发 Rust 首跑失败（屏幕观察 timeout、Git 默认分支 fixture），记录保留；命令局部设置 Git init.defaultBranch=master 并降低并发的重跑为 **614 passed / 1 ignored**，ignored 未执行。baseline 的 Clippy/Git 失败另用独立 archive/target 核对；未抑制 lint，parser 等价改写后 clippy 通过。head `4a7d8fb` 的 [CI run 42002287962](https://github.com/zuohaisu/viva/actions/runs/42002287962) 为 success（rust / acceptance-tools / pi-extension）；实际 acceptance job 日志逐条记录了三项真实 old/current binary 场景的 `passed: true`，包括旧宿主退出与原 shell PID 保留，不只是绿色状态。CI 是独立执行环境，不是独立 QA 结论；本地 rerun 亦不称独立 QA。
- 所有 session 为任务自建 fixture；客户端可能用 SIGKILL 回收，退出状态原样保留，**不构成 detach/UI/人工视觉通过**。现有 receiver 的 ACK 早于完整 adoption，post-ACK 失败仍是完整交接需要补的安全缺口；当前 same-UID owner 路径亦不是完整成员授权集成。

下一步仍须完成旧 Viva→Herdr 真实导入/失败恢复、领域与全部 ingress 授权/脱敏、新底座默认入口及旧入口退役、最终包与实际安装/人工验收；#191 保持开放。无用户会话操作、数据迁移、版本变更或发布。

## 9. #196 独立 QA 后修复：prepared READY（截至 head 659213c 的历史记录）

本节取代 §8 对 `4a7d8fb` 的当前缺口状态，不改写该 head 的原始证据。Haisu 转交的独立 QA 因 Bash/Grep exit 137 仅做静态/API 审核，未复跑命令；结论针对 `4a7d8fb` 为不可给出可合并结论，F1 为阻塞。dev 复核确认 ACK 过早是实际缺陷，不用“以前就有”或 PR 风险披露代替修复，也未请求 owner 接受丢会话风险。

分支修复 commit `03a7b818a414d4b979d682188cd86a971d9722dd`（[PR #196](https://github.com/zuohaisu/viva/pull/196)）：

- **F1**：接收 manifest/fd 不再 ACK。先绑定接收端控制 socket、以不迁移 schema/不 crash-reconcile 的方式连接原 store、验证并安装全部终端/归属，创建停在 gate 上的 reader 和 execution watcher，并通过真实 listener 的 Ping 往返；全部成功后才发 prepared READY。准备失败取消候选资源，不消费发送方回滚所需输出、不停旧进程。发送方 v2 只接受完整且 source-host 匹配的 READY；冻结并排空在途 effects，拒绝新增效果。descriptor 用 RAII/CLOEXEC，清理 socket 按 inode 归属。
- **提交后端点发布**：历史 v1 sender 会在 ACK 后 unlink `server.sock`，所以不能靠“收到 fd 后先退出旧宿主，再尝试绑定”修好。复用现有 Host/listener，在同一个私有 VIVA_HOME 预绑定两个交替候选名之一；常规名只是该 listener 的 alias。alias 失败不丢掉唯一 owner，当前客户端可连接同一新宿主的已绑定端点。它不是第三个 daemon、第二套长期底座或旧 UI 回退。可恢复的准备/绑定/收养/发布故障有测试；不声称对任意时刻 OS kill/crash 提供分布式 crash-atomic 保证。
- **执行事实**：live handoff 不再走 crash reconcile 而把仍运行的 Execution 写成 stopped；接收方预备并接续退出 watcher。真实 receiver binary 的连续两次交接测试保留 running/attribution；显式停止后记录进程退出，Task 不自动完成。非本进程子进程的退出码可能不可观测，结果明确 unknown，不伪造成功。
- **F2**：哈希不表示新旧顺序，尤其 PR 不改 package version。按接管协议/schema 能力判兼容，不虚构同版本构建的顺序；不兼容 v1 接收候选在改动会话前被拒绝，也测试了即使候选错误声明能力、实际旧 receiver 拒收 v2 时 sender 仍回滚保活。不声称禁止所有更低 SemVer/更早但兼容的构建。
- **F3**：历史 JSON 与 `workspace-default.log.gz` 含 `/Users/zuohaisu/orca/workspaces/viva/herdr/...` 的绝对路径，保留原字节并在 PR 明确披露。已检查 JSON 及解压日志的路径/特定凭据形态，结果在 path-scan；无这些模式命中不是“所有 secret 必不存在”的证明。未来 probe 仅记录 basename/hash，并执行不可变私有拷贝，避免并发 cargo build 改写路径造成错误 hash 对照。
- **F4**：失败直接报错的行为变化属实；但自动附着旧工作台不是已批准契约。错误增加同 VIVA_HOME 下 `viva status`、server.log、重试安装版的指引，不为强制升级停/重跑任务。真实失败场景检查原 host/PID/终端仍可工作、不进入旧工作台、提示含恢复步骤。另补 restart 的 owner-only 拒绝：member/grant caller 即使省略 member 也不能重启宿主，两次拒绝均有 audit；完整 worker channel/ingress 接入仍属 #191 未完成工作。

证据：`research/herdr-191/qa-196/` 的两个旧 binary 失败复现、10 个 `ready-*` 故障/交接场景、源码 SHA-256、原始日志无损 gzip。原 binary hash 与 `4a7d8fb` 已提交 packet 一致。本地 build/fmt/clippy、25 audit、24 acceptance tools 通过；进程局部 Git 默认分支设置和 2 test threads 的完整 Rust 为 **618 passed / 1 ignored**。默认并发失败保留：初轮缺少 committed event 已修；另一次旧 agent-handoff fixture 的 ENOENT 原因未确定，不称 PASS。开发复跑不是新的独立 QA。

`03a7b81` 的 [CI 42369819728](https://github.com/zuohaisu/viva/actions/runs/42369819728) 整体失败：10 项 actual-binary/fault 场景和 Pi job 通过，两个 S3 单元测试却等待“socket 路径必须消失”，正常 alias 立即重建导致轮询看不到空档。日志明确两 receiver 已 resumed 后旧断言才失败。后续 commit `659213c0861ad1c43f67cbf66f8a4a196991d792` 只改测试身份判据：等待新 host_id，保留旧 host join、同 terminal/history/input、分段 ANSI 色彩断言，不延长超时、不 skip。失败日志与跟进记录保留。

该阶段 `659213c` 的 [CI 42370589974](https://github.com/zuohaisu/viva/actions/runs/42370589974) 为 success（rust / acceptance-tools / pi-extension）。dev 已读 actual acceptance log，确认 10 项分别执行且 passed，包括拒绝旧 receiver、准备失败旧宿主保活、真正 sender 回滚、常规 alias 不可用仍保留新 owner，不只检查 step 绿色。CI 与独立 QA 分开记录；**需新 head 复审，不能把旧 head 阻塞结论或 CI 绿色改称可合并**。#191 的 Herdr 原生接入、跨 backend 实测、默认入口/安装包、真实设备/人工 UI 仍未完成；该阶段无用户会话操作、迁移、版本 bump、merge 或 release。

## 10. 2026-11-08：源码库首次接线与原生客户端实测（PR #197，开发门，非默认切换）

**先修正 #196 的当前状态**：owner 已于 2026-11-08 合并 [#196](https://github.com/zuohaisu/viva/pull/196)，merge `76d81cf9c48a69b11266c3749107b6878bd6c28c`；[main CI 42430689255](https://github.com/zuohaisu/viva/actions/runs/42430689255) success。§9 的失败、静态 QA 范围和当时 pending 状态保留，不根据合并或 CI 编造独立复跑结论。

[PR #197](https://github.com/zuohaisu/viva/pull/197)，当前 head `4ee6ec200d932703fa94c6d74d2caa0a3207890e`，从该 merge 继续同一任务分支/worktree。代码 `ecbb07e`，启动性能跟进 `0363fc6`，原始/派生证据及代码局部构建说明 `4ee6ec2`。这次确实编译了导入的 Herdr，但**不是 #191 完成或可安装的升级候选**：

- 将原 `main.rs` 实现提取为可调用库；独立 Herdr entry 与 Viva 共用同一实现。Root 通过临时 default-off `herdr-runtime` 开发 feature 的 `viva runtime …` 直接链接它；不执行外部 `herdr`，不新写 TUI/PTY，不加代理 daemon。移植主体只新增参数/Context 接点，不改原渲染实现。
- 在同一原生 server 内注入窄 `DomainServices`，复用 Core Store、MemberRegistry、TaskRegistry 和 append-only events。真实 JSON `viva.snapshot` 返回 canonical member/task、实际 PID 和 host incarnation；`native_domain_attached` 是明确标记为 **domain attached、尚非 listener ready** 的原始事实，不假作 Execution launch。现存库只按当前 migration 集合附着，不迁移、不 crash-reconcile；新私有库正常初始化。成员 dispatch、Execution/LaunchSpec/退出绑定仍未接。
- Embedded config/state/API/client socket 不继承 `HERDR_SESSION`、两个 socket override、`HERDR_CONFIG_PATH` 或 XDG 指向其他产品；真实 fixture 证明外部 sentinel 未动。禁用 embedded self-update、manifest 自动刷新、插件启动/执行与未接脱敏的磁盘屏幕历史。未知自动化来源标为 unbound，不从 member/grant 参数推断 owner。
- JSON stop/live_handoff/workspace.create 携伪造 member/grant 的三种请求，实际 binary 拒绝且 Core 留 audit；legacy status 在活预览 home 下不伪报离线或启动旧宿主/旧 UI。App、client-shell early path、plugin 与 CLI 有开发期拒绝 glue，**不能据此宣称 raw client input/attach 的来源绑定、正向 live grant 或全入口 admission 已完成**。本阶段既有 native UI channel 的信任边界仍未成为 Viva worker authority；只准任务自建隔离 HOME/VIVA_HOME。
- 真实 `viva` 的原生客户端自动拉起同一 executable 的 `runtime server`，输出编码的 printf marker（命令本身不含明文 marker），ctrl+b q 客户端真实 exit 0；宿主 PID/incarnation 不变，再附着保留 live shell variable。清理另按私有 PID/start/argv 验证后完成；**客户端 detach 证据不等于 server stop/reap、成员 Execution、安装或人工视觉通过**。不把普通 shell 猜为 Viva member。
- 根 CI 新增真正编译 native feature、源库/维护/冻结 codec 与原生 PTY 的 job，不再仅依赖旧 Root CI。Core 默认工作台/安装/发布仍未切换。预览对活 legacy host 的拒绝只是 §5 隔离开发门，不能替代 §4B 正常升级必须自动尽力继承旧会话；后续默认切换必须实现跨 backend 接管，而不是保留此拒绝当产品方案。

**实际本地验证**：原生 feature 全 workspace **619 passed / 1 ignored**；default feature 受控前轮 **618 passed / 1 ignored**；上游隔离 nextest **3,715 passed / 12 skipped**；维护 **156 passed**；原始/派生审计 **26 passed**；acceptance tooling **24 passed / 0 skipped**；default/native/nested clippy、fmt、diff-check 通过。忽略/跳过没有执行证据。Root 默认编译器与原生源码 pinned Rust 1.96.1 分开记录；Zig 0.16.0、nextest 0.9.150、Git 2.51.0、uutils 0.2.2 均复用已验证工具，不改原 pin 掩盖故障。

**失败不擦除**：原生-linked debug binary 约 115MB，现有未优化 SHA-256 使控制 socket 约 7.97s 才出现，超过未改的 5s M1 test；在已记录 commit `ecbb07e` 重现。复用原 RustCrypto 的 dev/test 优化并保留 native source/line debug info，未改测试断言/期限/skip。单独 sha2 优化后的首次失败和随后通过均保留，不编造首载波动原因；最终完整 619 passed，最后 socket-only 测量约 3.65s，不宣称任意负载时限。另保留 API schema/literal/风格编译故障、shared-process SIGPIPE（改用上游 nextest，不删测试）、在 main `76d81cf` archive 同样复现的 Apple Git 默认分支 fixture，以及维护错误 CWD/缺少真实工具的失败。修工具环境后完整重跑，不改测试凑过。

证据在 `research/herdr-191/native/`：`validation.json`、源文件 hash、派生 tree `43ebf968bd8cc09f1f6a1a594408b085c7271efa`、独立 lock inventories、原生实测 packet、58 份无损 gzip。原始 A 仍固定 `48ce171` / `98b3f4e`，新增测试还约束当前 vendor/assets/native sources/locks/frozen protocol 未动。Root 新组合图不是原 155 包基线或最终 linked SBOM；最终随包许可仍待实际产物核验。日志含构建绝对路径，JSON/解压 gzip 的有限凭据形态扫描无命中，不是普遍 secret clearance。

**精确 head CI 已验证**：[42500294717](https://github.com/zuohaisu/viva/actions/runs/42500294717)，head `4ee6ec200d932703fa94c6d74d2caa0a3207890e`，rust / acceptance-tools / native-runtime / pi-extension **四 job success**。dev 已读取 actual native job log 并下载其 JSON artifact：4 项继承 M1 PTY contract + 1 项真实 bridge 均执行通过；156 maintenance、3,715 native tests 执行通过（12 skipped 未执行）；原生 autospawn/真实 PTY/exit-0 detach/同 host incarnation/保留 shell state reattach/exact fixture cleanup 的 packet 为 `passed: true`，执行 binary SHA-256 `b3a01df3f675bce30cecbab647f5ee61b6029f078ebf901136e1cf8ac60075de`，不是只读绿色状态或旧 Root CI。该 artifact 明确 cross-backend `not_tested`、human visual pending。独立 QA、实际 MacBook Air/Tailscale 安装及 `HUMAN_VISUAL_REVIEW_PENDING` 仍分别未完成，CI 不替代这些证据。下一步仍是全入口 host-bound authority、真实成员执行归属/退出与脱敏、跨旧 Viva→Herdr 自动继承/失败恢复，之后才切默认并退役旧入口、核对最终包及实装。M1 不退出，#191/#187 保持开放；无用户会话/数据操作、版本变更、merge 或 release。

## 11. 2026-11-09 后续：真实连接事实与 Core worker-channel 校验基础（仍非原生成员执行）

按用户“继续”指令，#197 更新到 `b6a62ce0a503e6f8a2a5457a0572e00864064fd0`（代码 `f2d4e01`、原始证据 `b6a62ce`）。§10 的四 job success 只属于历史 head `4ee6ec2`，不能冒充本 head 的 CI/QA。日期按本地开发轮记录；GitHub run 使用 UTC。

- 原生 JSON API 现在在真实 accepted socket 上取连接对端 PID/UID，传给 Viva 拒绝 ledger。先检查已有 Interprocess `peer_creds`：其原 pin/Root 组合版本在 Darwin 都不给 PID，故只以 `LOCAL_PEERPID` 补此真实缺口；UID 与其他平台 PID 复用原库，不改版本/pin。实际 binary 测试给请求塞伪造 `transport_peer`、PID=1、UID=0 和 User 声明，记录仍是实际 client 的 OS PID/UID，不是 payload 或 server PID，actor 仍为 **unbound**。
- 这些只是连接事实，不是 principal、owner 或当前 FD writer 的证明。PID 复用、fork/SCM_RIGHTS 继承描述符须继续做生命周期绑定；获取失败为 unknown，不提升权限。Mac 实际执行已测，其他发行/SDK 不因此宣称支持。
- Core 复用 ChannelRegistry、worker_credentials、canonical Execution 与 AuthorityEngine，新增 `check_bound_worker_action`：host-issued MemberExecution channel 与 active credential 的 channel/execution/member 精确相符、Execution 为 Running 后，才以其 canonical member 检查 live grant；没有请求 member 参数或“缺字段就 User”路径。未知/伪造/撤销/跨 channel、停止执行、错 member 都拒绝，拒绝固定 marker 不保存传入 bearer；缺失/过期/撤销 grant、错 principal/task、保护动作仍走原 engine。User/AgentCli/TestRun channel 不通过这个 worker 专用解析器。
- **4 项 Core 正负测试是 canonical DB/channel fixtures，非真实 Native member process**；只有实际 socket peer/refusal/原生 UI 与 PTY 用新 binary 运行。新 helper 还未接到原生有副作用操作；channel 实际签发、进程/连接绑定、真实 intent/spawn/LaunchSpec/pane/exit、全入口与脱敏仍未完成。不得把它写成 #191 全身份/执行集成 PASS。
- 本地 full native-feature workspace **623 passed / 1 ignored**；native nextest **3,716 passed / 12 skipped**；四项权限 fixture、实际 socket 单测、更新的实际 bridge、default/native/nested clippy、fmt/diff/audit、真实 native PTY/detach/保留状态 reattach 通过。最初少导入 StreamCommon 编译失败保留。一次验证把 default/native Cargo 测试并发用于同一 target，改写了 mutable `target/debug/viva`，bridge 正确报 feature-disabled；停止混 feature 同 target 构建后串行完整通过，不改期限/skip/断言，不当 peer 身份失败或产品 PASS。

证据 `research/herdr-191/ingress/`，含源码 hash、派生 tree `eac7456035b94ab59085a81521bd4e34d4ffe0f9`、15 份无损日志、真实原生 probe 和有限凭据扫描。原 A 和 §10 证据不重写。

该阶段精确 head `b6a62ce` 的 [CI 42550898728](https://github.com/zuohaisu/viva/actions/runs/42550898728) 后续四 job success。已读 actual native log/artifact：4 M1 + 1 updated bridge、156 maintenance、3,716 native tests 执行通过（12 skipped），原生 PTY/detach/保留状态 reattach packet passed:true，binary SHA256 `b4f9289b42454cc2e8324a06a4a979e693f50a284b618844cfdb4df816683a30`。这是该 head CI，不是后续 head 或独立 QA。下一步先完成真正 host-issued channel 与 live process/descriptor 的绑定，再接 Native 的实际成员执行效果；之前所有跨 backend/默认切换/最终包/实装/人工 UI 门保持未完成。无用户数据/会话操作、版本 bump、合并或发布。

## 12. 同轮继续：Core launch preparation 脱离旧 Host（当前 head 2e10b50）

[PR #197](https://github.com/zuohaisu/viva/pull/197) 再更新为 `2e10b50640ee9e0b25e8a8244f889daf918301f0`（代码 `90c6ad9`，原始证据 `2e10b50`）。这是为 Native 真实执行准备可复用 Core 接点，**没有继续重写旧 UI，也不是 Native 已能执行成员任务**：

- 已检查 `server::dispatch` 的 canonical grant/principal、task/location、attribution 和幂等 intent 准备逻辑；其与旧 PTY Host 耦合，直接实例化旧 Host 会违反单 owner 方向。现将这些原检查移入 `TaskRegistry::prepare_member_dispatch(DispatchRequest)`，既有实际 dispatch 改为复用它；没有新 scheduler/PTY/状态表或第二套 authority。
- 目标成员 principal、live grant/action/task、finished task、absolute cwd、已登记未释放 worktree、归属快照及 replay 的 task/member 边界顺序/语义保留。既有 ingress、pause/effect fence 和真实 spawn/confirm/exit 仍由调用方负责。新方法不认证 caller、不是长期授权 lease；Native 必须在真实效果前建立 host-bound identity 再调用。
- LaunchSpec 仍用同一份已捕获 model/tool config，重构后的 caller 从 canonical Execution 取它；旧代码原本的 local binding 也已捕获，因此这是保持语义，不编造旧配置重读缺陷。准备只创建 Requested intent/Execution，不是 PID/launch 成功，不自动完成 Task。
- 3 项不构建 Host 的 Core 准备测试证明：immutable attribution、同键不重复、不同 task/member 不串 replay、revoke 后不能把 replay 当授权、坏 cwd/未知 worktree/finished task 不创建 intent。11 项既有真实 dispatch 测试通过；完整 default workspace **625 passed / 1 ignored**、native feature **626 passed / 1 ignored**，clippy/fmt/diff/audit 和真实 native PTY/detach/reattach 再通过。native 源码本轮未变，§11 的 3,716/12 只按其实际 head 记录，不冒充新 head CI。

证据 `research/herdr-191/preparation/` 含代码 hash、9 份无损日志、原生实际 packet。初次抽取遗漏 local binding 的编译错误保留，后改读同一 canonical snapshot；不删测试/断言凑过。精确新 head `2e10b50` 的 [CI 42553595051](https://github.com/zuohaisu/viva/actions/runs/42553595051) 四 job success。已读 actual native job log并下载artifact：4 M1 + 1 bridge、156 maintenance、3,716 native tests 执行通过（12 skipped 未执行），原生实际 packet passed:true，binary SHA256 `f60c5c5d40a0f48d8c3ac251c176f9b9258581dcf6d56ea8c452d603f2084f03`。不以旧两轮绿色代替本轮，也不以本轮 CI 代替当前 head 独立 QA/人工 UI。

该阶段下一步为实际 Native channel 签发/进程与连接绑定、真实成员 spawn/LaunchSpec/pane/exit；下面 §13 只先接 owner frontend，不完成成员执行。

## 13. 原生 raw client 的 owner-only capability / process admission（当前 head 9ac50b3）

[PR #197](https://github.com/zuohaisu/viva/pull/197) 当前为 `9ac50b3d7672c5c188f6e37c54e7c355ef613999`，代码 `e25cee6348bf9f19bf18ec563fc028c785635af7`，证据 `9ac50b3`；派生 Herdr tree `e5f4bcfd43f278bc434922d2966d58624a09f992`。**这是受限开发入口的 raw frontend admission，不是 Native MemberExecution / AgentCli 全来源鉴别，也不是 #191 验收。**

### 13.1 复用和入口

复用 Core `ChannelRegistry` / `CallerIdentity`、已有 UUID 凭证来源、canonical event/Execution/worker credential，以及 native accepted-socket PID/UID 和 macOS 既有 `proc_bsdinfo`（Linux `/proc` marker 代码尚无本轮 Linux runtime 验证）。缺口是 raw hello/input 没有 host-issued capability/process binding；新增最小 `native_runtime/client_authority` glue，不新建 daemon/PTY/role model/状态表/scheduler/crypto 平台。

- 只有 native API 和 client **两个端点都成功绑定后**，才在私有 runtime 目录发布 0600 owner capability 文件。随机 secret 与 channel ID 分开；channel ID 仅是 correlation ID，不是凭证。检查 account ownership/regular file/私有 mode，拒绝普通及 dangling symlink、未知文件；正常原子替换，不宣称 crash-atomic。
- 实际 native frontend 在 raw connect/reconnect 前经 `viva.client.authenticate` 用 host capability 验证；server 使用真实 socket PID/UID，JSON role/peer 字段不能覆盖。客户端 self-lifetime claim 只与 OS 当前 process marker 比较，不自行成为身份事实。缺失/不符即拒绝，登记的是 host-issued User-capability channel。
- raw hello 解码之前、每个转发 frame 之前均重新验证 channel/UID/process lifetime。canonical `native_client_admitted` 记录安全的 channel ID、host incarnation、实际 PID/UID/lifetime；**审计写成功后才安装可用 binding**。失败不会留下可用 raw channel。secret 不写 event，typed request Debug 脱敏。
- 客户端在 5s 内仅重试显式 readiness gap 或私有文件发生的 credential rotation；不把未变化的坏凭证当成可用权限，不重放执行效果。旋转微时序未作确定性 fault injection；已验证真实启动/重连及 Core stale-key/lifetime/audit failure fixtures。

### 13.2 必须保留的安全/阶段边界

**User-capability possession / process admission 不是 Haisu 本人意图证明、不是当前 FD writer 证明，也不是同 UID OS 沙箱。** 同 UID 程序可以访问同账号文件；不能把此原型写成「所有外部 AgentCli 已不能获得 owner」。Native 的真实受控 worker/process/session/descriptor binding 仍待接。

在此之前，owner-only 预览对 canonical `requested/running` execution 或任意 `active` worker credential 保守拒绝：启动时在创建普通 shell 前检查，admission/raw effect 时再检查；现有记录不迁移、不 reconcile、不伪造停止。这是**明确不可直接默认发布**的开发门，启用 Native member dispatch 前必须由真实成员/AgentCli 生命周期绑定替换。它**不修订**已批准的正常升级自动继承契约，也不要求用户正常升级时先手停旧任务。原默认入口、legacy retirement、cross-backend takeover 都未完成。

### 13.3 原始证据与未验证项

`research/herdr-191/client-authority/`：50 份无损日志、8 份 packet、20 份 source hash、有限凭证形状扫描。日志保留绝对构建/私有 fixture 路径；扫描无命中不是通用 secret clearance。

- 记录的 pre-fix `2e10b50` git archive 构建（不是原 CI artifact），SHA256 `3a11bfcfa4a85fa0abdb3550325a229aebe58e159fbb743f09529e5d13f6e66a`：native PTY/detach/保留状态 reattach 正常，但 unbound same-UID raw socket 没有在 hello 前被关闭；超时明确算非拒绝。旧 auth method 不存在，`invalid_request` **不是**伪造凭证被接受的证据。
- 最终 native-feature workspace **631 passed / 1 ignored**；Core 4 admission fixtures、真实 bridge 2、继承的实际 PTY 4 均执行通过。4 fixtures 不是 Native member spawn 或强制 OS PID recycling/FD transfer 证据。
- 真正私有 immutable binary SHA256 `ef061fd50f620aecdc7a9c6157b587e74f426d831e4d7efd04df32cd66a04393`：raw unbound EOF/reset、invalid capability `untrusted_client`，同时 native PTY/ANSI/detach0/same host/保留 shell state reattach、两个不同 frontend PID 的 canonical admission 均通过，fixture 已退出。不是人工 UI / 跨底座继承。
- 原生全套首次 **3,716 passed / 1 failed / 12 skipped**，fake-SSH-start 2s wait 超时；若干单测复跑也失败。未改测试的相同 scenario 对保留的**原始** e35f393 二进制（SHA1618b899…）也复现。私有 HOME 的原始对照通过，但派生 targeted 私有 HOME run 也曾失败，因此**不认定 HOME、SSH 环境、负载或 cold cache 为已证实根因**。最终不改断言/超时/skip 的完整私有 HOME/VIVA_HOME/XDG nextest run **3,717 passed / 12 skipped**，所有失败日志保留。
- Root/nested clippy、official JSON schema 生成、fmt/diff、audit26、maintenance156、Python/YAML syntax 均通过。保留初次编译 timeout、test 误用 crate-private attach、needless-return lint 和 YAML `::` plain-scalar 错误；分别真实修正/重跑，未放宽规则。
- 当前 head [CI 42589386737](https://github.com/zuohaisu/viva/actions/runs/42589386737) 执行中，**不是 PASS**；新增 native CI 专门执行 4 Core admission fixtures。§12 的绿灯只属于旧 head，不替代本轮。当前 head 独立 QA pending。

下一步：真实 Native MemberExecution/AgentCli channel 签发与 process/session/descriptor binding，使用 §12 Core preparation 接真实 spawn-confirm/LaunchSpec/pane/exit 和 live grant/全入口/脱敏，再做自动跨底座继承、默认替换、包/更新、实装及 Haisu 人工 UI。#191 / #187 保持开放，M1 不退出；未改版本/原始 pin、未合并或发布。

## 14. 2026-11-10 原生 owner dispatch 接到真实 pane 进程与退出（PR #198，开发门）

[PR #198](https://github.com/zuohaisu/viva/pull/198) 当前 head `cfaed7e`（第二轮 R1 修复 `688a98d`、证据 `cfaed7e`；第一轮 QA 修复 `c41fe71`、证据 `851afd4`；原实现 `a437d59`、signal 测试 `744bceb`、CI wiring `5bc16b8`；base `2e11596`）。**这是 owner 发起的 native dispatch 首次接到 canonical Execution、真实 pane 子进程和真实退出；不是成员发起 ingress、跨底座继承、默认入口、打包/实装或 #191 验收。**

### 14.1 已接

- 新增唯一 native effect API `viva.execution.start`；只有实际 socket peer 通过 host-issued owner capability 校验后才允许。请求中的 role/member/grant/peer 声明不能成为身份。
- 复用 `TaskRegistry::prepare_member_dispatch`（grant principal、live action/mode、task、absolute cwd、known worktree、idempotency）、`confirm_launch`、`LaunchSpec`、`record_exit`/`record_result`；持久化 pause gate 在任何进程创建前检查。
- argv 作为 pane root process 直接启动，无 shell 拼接；拿到真实 child PID 与 OS start marker 后才 confirm；spawn/confirm 失败关闭 pane child，并把 intent 记为 unresolved。
- pane death 回传真实 child exit code；signal/unknown 记旧 `-1` sentinel 且 `exit_code_known=false`；进程退出不完成 Task。
- owner-only 开发门现在只放行本 host 自己 prepared 的 execution；预存/unowned requested/running 与 active worker credential 仍拒绝。
- 幂等/拒绝：同一 request_key 返回原 execution/PID，不再 spawn；错 member/grant 被拒并审计，audit 不含 argv/request key。

### 14.2 证据与边界

- 本地 `native_execution` **6 项真实 binary 测试**通过：unbound 拒绝、单执行（PID/LaunchSpec/exit 7）、错 member + replay、两成员/两任务（不同 PID，exit 0/3，任务不 done）、signal 退出记 unknown、spawn 失败不污染 owner gate；另有 `native_runtime::tests` 与 herdr `close_workspace_reports_execution_panes_before_removal` 覆盖关闭结算/replay 状态。
- 既有 `native_runtime_bridge` 2 + `m1_terminal` 4 通过；preview snapshot 改为 `owner_gated_launch_spec` / `pane_bound_owner_dispatch`。
- 本地 native-feature workspace **389 lib passed / 1 ignored**；40 个 test target 通过。3 个 target 仅因当前主机阻断 `/bin/ps`（Operation not permitted）失败（plugin_runtime / server_restore / v05_terminal）；同一 computer/server_restore 失败在 base `2e11596` 复现。未改测试/超时/skip 凑过。
- 当前 head [CI 42788752022](https://github.com/zuohaisu/viva/actions/runs/42788752022) 四 job success；native job 实际执行 `native_runtime::tests` 与 `running 6 tests`，原生 probe `passed:true`，binary SHA-256 `3a9a6831ad8b7bcc56c75aa962e59165338bb25a33a5e6acd652541fe1b132da`，cross-backend `not_tested`、human visual pending。该 CI 不替代独立 QA 或人工 UI。
- native/nested/default clippy、fmt、diff check 通过；schema 97 行 additive 更新。
- 证据：`research/herdr-191/execution/`（原始测试/工作区日志、base 环境失败对照、source hashes、validation）。
- 未接：member/AgentCli channel 签发与 process/descriptor ingress、全入口 live grant、原生落盘脱敏、stop/pause/resume、跨旧 Viva→Herdr 自动继承、默认入口/旧 renderer 退役、最终包/SBOM/实际安装/更新、独立 QA/人工 UI。Native host crash/restart 不 reconcile；预览 fail closed，执行命令不会被重放。
- #191 目前在 GitHub 显示 CLOSED，但其关闭门槛未达到；本 PR 不关闭它，需 owner 重开或明确余项归属。

### 14.3 独立 QA 修复（head 851afd4）

独立 QA 对 `5bc16b8` 报告 F1–F5；dev 判断全部成立并修复，未拒绝任何一条：

- **F1（重要）**：正常关闭 pane/tab/workspace 时，原路径先删状态再关 runtime，`PaneDied` 无法再解析 pane，execution 停在 running。现在关闭路径在删状态前用 public workspace/pane ID 调 `execution_pane_exited(..., None)`；未知退出记 `-1`/`stopped`/`exit_code_known=false`，释放 binding/owned，重复关闭为 no-op。测试：herdr `close_workspace_reports_execution_panes_before_removal`、Viva `execution_exit_settles_and_releases_the_owned_binding`。
- **F2**：`viva.execution.start` 响应新增 `intent_state`；fresh 为 `confirmed`，replay 返回记录的 `confirmed`/`exited`/`unresolved`，旧 pid 不再被呈现为 live。测试覆盖 running 与 post-exit replay。
- **F3**：manifest 以最终证据重新生成并排除自身（自哈希不可能稳定）；33 项、0 mismatch。
- **F4**：spawn/confirm 失败保留本 host owned 的 unresolved execution，owner gate 不再被永久污染；新增 deterministic `spawn_failure_does_not_poison_the_owner_gate`。
- **F5**：`PaneDied(Handoff)` 不再结算 execution；活 PTY 迁移不是进程退出。当前 preview 不可达，但 guard 已在。

本地 full native workspace **390 lib passed / 1 ignored**、40 targets；3 个 target 仍仅因本机 `/bin/ps` 受限失败（base `2e11596` 已复现）。未切默认/实装/QA/UI；#191 仍不完成。

### 14.4 第二轮回归：tab.close 顺序修复（head cfaed7e）

第二轮 QA 对 `851afd4` 发现 R1：tab.close 在 `confirmation_required`/`tab_close_failed` 之前上报执行退出；若用户取消关闭，pane/进程仍存活但 canonical 已记 unknown 退出并释放绑定。**R1 成立**，已修复：

- 先做 worktree-group 确认；用删除前的 public workspace/pane ID 预计算 targets；只有 `close_tab` 成功后才通过 notify seam 上报；确认失败/关闭失败不上报。
- 新增 `confirmation_required_tab_close_does_not_report_execution_exit`；既有 last-tab close、pane close confirmation、workspace close report 测试保留。
- **O1**（非本 PR 引入）：直接 socket API `pane.move` 改变 public pane identity，旧 `(workspace_id, public_pane_id)` 绑定在后续关闭时失配；owner 前端 allowlist 无 `pane.move`，作为已知限制记录。
- **R2**：重启后 DB `requested/running` 无 host-owned 协调，owner gate 继续 fail-closed；PR 已声明，非本轮新缺陷。

当前 head `cfaed7e` 的 [CI 42797344309](https://github.com/zuohaisu/viva/actions/runs/42797344309) 四 job success；native job 实际执行 `native_runtime::tests`、6 项 `native_execution`，herdr nextest 全绿，probe `passed:true`。未切默认/实装/人工 UI；#191 仍不完成。

### 14.5 第三轮回归：通过（head cfaed7e）

独立 QA 第三轮对 `cfaed7e` **未发现可确认的阻塞问题（通过）**。R1 修复的确认顺序、删除前 target 解析、成功后才上报以及拒绝路径不 notify 均经静态与本地实跑核对；O1/R2 仍为已声明限制。

- 本地 21 项去重测试通过；CI [42797344309](https://github.com/zuohaisu/viva/actions/runs/42797344309) 四 job success；native job 的 herdr nextest **3719/3719 passed（12 skipped）**、`native_execution` 6 项、probe `passed:true`。
- **O2（非阻塞）**：`closes_workspace` 分支 tab 级上报后，`close_workspaces` 会对同 workspace 的 pane 再上报一次；Viva 端幂等 no-op，仅冗余调用。
- **C1（覆盖缺口，非阻塞）**：tab.close 成功路径的 notify 只有静态接线；后续补 positive-path seam 测试。
- QA 结论不是 GitHub approval；合并权仍在 owner。

下一步：真实 MemberExecution/AgentCli channel 与进程/描述符绑定，再把 member-initiated effects 接到同一 canonical ingress；之后才跨底座继承/默认切换/打包实装/人工 UI。

## 15. 2026-11-10 原生成员 ingress：host 签发 channel/credential 与进程绑定（PR #199，开发门）

[PR #199](https://github.com/zuohaisu/viva/pull/199) 当前 head `a01dc06`（实现 `1877f4a`、证据 `c19e8b8`、fast-exit 修复 `dc645de`、新证据 `a01dc06`；base `70e1686`，即已合并的 #198）。**这是第一条成员发起的 native canonical write；不是完整成员执行、不是 AgentCli prompt/wait/report、不是 stop/pause/resume、跨底座、默认入口、包或实装验收。**

### 15.1 已接

- 准备 dispatch 时 host 签发 MemberExecution channel + worker credential（绑定 execution/member），仅通过子进程环境交付；不写 event/log/argv。
- 新增 `viva.member.report` 与 CLI `viva runtime member report --status <progress|blocked|failed|done> [--detail <text>]`；凭据只从环境读取，客户端只连已存在的 native host，不自动启动 legacy server。
- 服务端取真实 accepted-socket PID/UID：要求 UID 匹配、peer 是本 host 确认的 execution PID 或其 descendant、确认的 OS start marker 仍匹配；随后调用既有 `check_bound_worker_action(action=member_report)` 做 canonical grant 检查。
- 成功写一条 `native_member_reported`（execution/task/member/grant/channel/status/detail）；detail 先按 worker credential 做 redaction 再截断；不完成 task、不写 task_results。
- 拒绝写 `native_member_report_refused` 固定 marker，不含 credential/detail/argv/request body；退出或启动失败时撤销 credential 与 channel。
- owner gate 只接受“本 host 拥有 execution”的 active credential；foreign active credential 仍 fail closed。

### 15.2 证据

- `native_member_ingress` **5 项真实 binary 测试**：bound 报告 canonical/attributed + credential redacted + 退出撤销；外部进程持有效 credential 被拒（lineage）；grant 缺 `member_report` 被拒；退出后 credential 不能报告；foreign active credential 拒绝 host 启动。
- 既有 `native_execution` 6 + bridge 2 + m1_terminal 4 通过；native unit 1 通过。
- full native workspace **41 targets ok、390 lib passed / 1 ignored**；3 个 target 仍仅因本机 `/bin/ps` 受阻失败（与 base `70e1686` 相同）。
- native/nested/default clippy、fmt、diff check 通过；schema 52 行 additive；证据目录 `research/herdr-191/member-ingress/`。
- 当前 head 的 [CI 42842189070](https://github.com/zuohaisu/viva/actions/runs/42842189070) 四 job success；native job 实际执行 `native_execution` 6、`native_member_ingress` 5、上游 herdr nextest **3719/3719 passed（12 skipped）**；probe `passed:true`，binary SHA-256 `eb5ec4d411a4fa83a185358565ed6e6758934c54625d865009f7a6ecd9d34832`，cross-backend `not_tested`、human visual pending。该 CI 不替代独立 QA 或人工 UI。

### 15.3 边界

- credential 是环境中的 bearer secret；同 UID 进程可读，process lineage **不是 OS sandbox**。
- 报告需要 dispatch grant 的 actions 显式包含自由动作 `member_report`；只带 `dispatch_delegated` 的既有 grant 不能报告，本 PR 不放宽 grant。
- 快速退出：若进程在 OS start marker 可读前已消失，确认会如实失败并保持 unresolved；本轮将 marker 读取提前到 LaunchSpec 记账前，测试 fixture 改用 0.2s 命令而不再用零生命周期命令。
- 只有报告一个 effect；`done` 只是成员声明，不完成 task。
- detail redaction 仅覆盖 worker credential 本身；原生输出/落盘脱敏与 pane history 仍未接。
- lineage 在 macOS 用 libproc、Linux 用 `/proc`；Linux 未执行。
- 重启后 DB `requested/running` 与 active credential 无 reconcile，仍 fail closed。
- 未接：成员发起 dispatch、AgentCli prompt/wait/report、terminal control、stop/pause/resume、跨底座继承、默认入口、包/安装/更新、独立 QA、人工 UI。

下一步：把成员发起 dispatch 与其他成员 effect 接到同一 canonical ingress，再补脱敏与 stop/pause/resume；之后才跨底座继承、默认切换、打包实装和人工验收。

## 16. 2026-11-11 原生默认入口、跨底座 live 继承与 owner 控制（PR #199，open）

[PR #199](https://github.com/zuohaisu/viva/pull/199) 当前 head `1257b37`（owner 控制 `ce536f0`、导入计划 `9879998`、实现 `b5cc9f8`、继承测试 `2591c34`、CI 接线 `b5dafc9`、fixture 修复 `58b6a84`、证据 `33ecf96`/`1257b37`；base `70e1686`，即已合并的 #198）。这是**第一次真实的旧 Viva → 原生 Herdr 活会话继承**，也是第一次 feature 构建下裸 `viva` 进入原生默认入口。它是**降级导入，不是无损接管**，且尚未合并、未发布、未做人工安装/UI 验收。

### 16.1 已接

- **owner 控制**（`ce536f0`）：`viva runtime host pause|resume` 持久化 dispatch gate，暂停时拒绝新 native dispatch，恢复后重新放行；`viva runtime execution stop --execution <id>` 经 host 关闭真实 pane 并记录 deliberate exit、`native_execution_stop_requested` 与 `stop_requested=true`。两者都要求 owner capability；未知 execution 在状态变化前拒绝。
- **接收旧会话**：native host 在启动时检查 `server.sock`/`resume.sock`/`resume-next.sock`。旧 host 应答时，先读取持久化 SceneBook，再 `Ping` 取旧 PID、`ServerRestart` 取 handoff socket、`receive_entries` 取 protocol-2 manifest 与每个 terminal 的 PTY master fd；**收到 fd 后不做任何 ACK**，旧 host 仅是暂时 detach readers。
- **导入计划**：每 scene → 一个 workspace（稳定 id `ws-legacy-N`），每 tab → 一个 tab；孤儿 pane 保留在末尾 restored tab；同一 terminal 出现两次时首个放置生效。pane 使用连续 u32 id；行/列、child PID、SceneBook 中的 ANSI screen/scrollback 被带入；scene/tab 自定义名、tab 顺序与 active tab 保留。
- **Herdr 接管**：`embedding::Context.legacy_import` 把 `SessionSnapshot + HashMap<u32, ImportedHandoffRuntime>` 交给 `App::new_from_handoff`；每个 pane 的 master fd 进入 `HandoffRuntimeState`，reader 保持暂停。
- **ACK 铁律**：只有在新 host 接管完全部 pane、两个 socket 都已绑定且 `embedding::server_ready()` 成功之后，`LegacyConfirm::confirm` 才向旧 host 发 ACK；随后才 assume handoff ownership、unpause readers、请求 repaint。ACK 是消耗型句柄，提前 ACK 会成为类型错误；任何更早的错误路径只 drop fd，旧 host 收回 reader 并继续服务。
- **失败路径**：ACK 写失败时探测旧 host；若它仍在服务则中止（旧 host 保留会话），若已消失则保留已接管的 fd 并记录 `native_legacy_handoff_ack_unconfirmed`。成功时记录 `native_legacy_handoff_adopted`。
- **默认入口**：feature 构建下裸 `viva` 启动原生 runtime，`viva workbench` 显式保留旧工作台；`viva runtime server` 是 detached host 子进程。旧的 `viva status/shutdown/dispatch` 仍是 legacy 入口，native host 存在时明确拒绝，不静默回退。
- **stale socket**：只有“所有存在的 legacy control socket 都拒绝连接”（crashed host 的残留文件）才允许启动新的 native session；活 host 或卡死 host 仍阻止。stale 文件不删除，留给旧入口后续认领。
- **打包/更新**：release workflow 改为 `cargo build --release -p viva --features herdr-runtime`，hash-pinned Zig 0.16.0，包内补 herdr LICENSE/NOTICE/SBOM 并 smoke `runtime --version`；`viva update` 检测到运行中的 native host 时明确提示需终止后重启，不伪称已热替换。

### 16.2 证据

- `native_legacy_inheritance` **3 项真实进程测试**：旧 `viva server` + `ALIVE-42` shell → native 接管后 `pane.process_info` 的 shell PID 不变、`pane.read` 仍有 ALIVE-42、旧 host 退出 0、`server.sock` 消失；把 `workbench_layout` 在 fd 转移后改成 `not-json` → native 非零退出、不绑定 herdr.sock、旧 host 仍可执行 `STILL-42`、shell 仍活、记录 `live_handoff_failed`；crashed host 的 stale socket 不阻止 fresh native session 且文件保留。
- 必跑套件 **24 passed**（execution 6、member ingress 5、control 4、bridge 2、m1 terminal 4、inheritance 3）；viva lib 397 passed / 1 ignored。
- full native workspace **46 targets、656 passed / 1 ignored / 0 failed**（运行早于一处仅文案的 fidelity 字段修改；最终 head 已重跑受影响套件与 lib）。
- 上游 `live_handoff` **23 passed（串行）**；上游 lib 的本地单进程 runner 仍会在两个故意写关闭管道的测试处被 SIGPIPE 终止（两者单独运行均 passed），这是既有 runner 限制，CI 使用 nextest 隔离，不冒充完整本地通过。
- native/upstream/default clippy、fmt、`git diff --check` 均 exit 0；schema 生成测试通过且无 schema 变化；本地 release 构建（aarch64 macOS）1m11s，`viva 0.3.9` / `herdr 0.9.3` smoke 通过。
- 证据目录 `research/herdr-191/inheritance/`（日志、失败注入、source hashes、validation.json）。CI 曾在仅含证据的 head `b840e33` 暴露一次既有 fixture 竞态：`a_revoked_credential_cannot_report_after_exit` 用零生命周期 `exit 0` 启动，进程在 start marker 可读前消失而 confirm 如实失败；fixture 改为 `sleep 0.2; exit 0` 后连续 5 次通过，未放宽产品检查或超时。代码/测试 head `33ecf96` 的 [CI 42966871921](https://github.com/zuohaisu/viva/actions/runs/42966871921) 与最终证据 head `1257b37` 的 [CI 42969419791](https://github.com/zuohaisu/viva/actions/runs/42969419791) 均四 job success；native job 实际执行继承 3 项（加 execution 6、member ingress 5、control 4、bridge 2、m1 terminal 4），上游 nextest **3719/3719 passed（12 skipped）**；probe `passed:true`，binary SHA-256 `438866640c592e957a5f9832d4caca8b6cb8600b3a2fb1ffb9302dafb2bed39d`。CI 不替代独立 QA 或人工 UI。

### 16.3 保真与边界

- **保留**：活 child 进程与 PID、rows/cols、legacy entry 携带的 ANSI screen/scrollback、scene/tab 名称、tab 顺序与 active tab。
- **丢失**：legacy terminal id（重新分配 pane 号）、pane cwd（变为 native host 当前目录）、pane purpose/label、split ratio/focus/zoom（压平为等宽横向 split，首 pane 聚焦）、cell pixel size（假设 8×16）、agent state 与 worktree space。
- 继承只发生在 Unix；实现为 `#[cfg(unix)]`，实际测试只在 macOS aarch64 执行，Linux 未运行，Windows 不支持。
- 旧 host 在 ACK 后退出；新 host 持有复制后的 PTY master。child shell PID 不变，但前景作业/终端模式取决于 ANSI 与 recent screen 的恢复，不能宣称“工作台布局无损”。
- 所有真实接管测试只用任务自建 `/tmp` HOME/VIVA_HOME fixture；未操作用户真实 `~/.viva`。未 merge、未 approve、未改版本、未打 tag、未发布。
- release workflow 本身未执行（无 tag/release）；x86_64/Intel 产物、Linux、native host 原地更新、独立 QA 与 Haisu 的 MacBook Air 安装/人工 UI 验收仍未验证。

下一步：把继承后的 native 会话接入剩余成员 effect 与脱敏，补 Linux/Intel 验证，再由 Haisu 完成安装与人工 UI 验收；在这些完成前不关闭 #191。

## 17. 2026-11-11 owner capability 改为进程绑定 anchor + 登录 Keychain（PR #199，open，head af06697）

> **2026-11-14 supersession**：本节保留历史实现和测试来源；其中以登录 Keychain / 用户在场为本地启动与重新连接前提的产品选择，已由 Haisu 明确否决，当前要求见 §18。历史测试结果不因需求修订被改写，也不代表移除工作已经完成。

QA 第二轮在 `28f8552` 复现：一个不属于 host/execution descendant 的独立同 UID 进程，以及一个 setsid/double-fork 后脱离执行 ancestry 的 worker，都能读取 0600 `owner-channel.json` 并成功 `viva runtime host pause`。owner 裁定 **B：要求更强能力，不接受该限制**。本节取代 §13 中“双端点 bind 后发布 0600 owner capability 文件”的路径，也取代仓库 README/validation 里“同 UID 文件限制待 owner 决定”的表述；§13 与 §16 保留为历史记录。

### 17.1 实现（`62ba19f`）

- **anchor 不落盘**：每个 host incarnation 生成 `native-anchor:<host_id>:<random>`，作为 owner capability 的唯一形式。
- **生成者 TUI → 子 host**：TUI 创建管道并把 anchor 写入读端，通过 `VIVA_OWNER_ANCHOR_FD` 交给即将 spawn 的 `viva runtime server`；server 读取后移除该环境变量，只接受与 live host id 匹配的值。该传递复用 herdr 既有 daemon spawn 路径，不新增 daemon/secret 文件。
- **新 TUI reattach**：没有继承描述符的 TUI 先向运行中 host 的 `viva.snapshot` 取 `runtime_host_id`，再从 macOS 登录 Keychain（service `viva-native-owner`，account `<home>|<host_id>`）读取同一 anchor。Keychain item 的 trusted-application 列表为空，因此每次读取都由 OS 要求用户在场确认；`VIVA_OWNER_KEYCHAIN=0` 仅用于测试/CI 关闭该路径。
- **固定拒绝原因**：`owner_anchor_missing`、`owner_anchor_unavailable`、`stale_owner_anchor`、`owner_anchor_mismatch`、`owner_client_limit`；原 lineage 拒绝 `peer_is_host_descendant` / `peer_is_execution_descendant` 保留为 defense in depth，但不再是边界本身。全部拒绝写 `native_owner_auth_refused`，且**不产生 `native_host_paused`**。
- **轮换与陈旧**：host id 与 anchor 每次 host 启动重新生成；旧 incarnation 的 anchor 为 `stale_owner_anchor`，畸形/伪造为 `owner_anchor_mismatch`。Keychain 每个 incarnation 一项；旧项因 host id 检查而不可用于新 host，自动删除未实现（删除本身可能触发访问确认），需在 Keychain Access 手工清理。无静默文件 fallback。
- **平台**：Linux 本轮没有 user-presence provider，新 TUI 进程 reattach 明确拒绝（原 TUI 的继承描述符路径仍可用），不提供文件退化路径。Windows 不支持该入口。

### 17.2 证据（`62ba19f` 实现，`af06697` 证据 head）

- `native_member_ingress` **9 项真实 binary 测试**，新增：QA sibling 精确复现（独立同 UID 进程无 anchor → 非零退出、零 `native_host_paused`、audit `owner_anchor_missing`）；self-reparented worker（nohup + 忽略 HUP + 脱离执行 ancestry → 同样拒绝并审计）；reattach 进程持 anchor 重新获得 owner 能力并成功 pause 一次。
- 既有直接成员/继承 legacy 成员拒绝、live execution adoption/stop 与 scrollback 继承测试保持通过；必跑 7 个 native binaries **33 passed**（CI 六 binaries 29），native lib **400 passed / 1 ignored**。
- `cargo test --workspace -- --test-threads=1`：46 targets、**625 passed / 1 ignored / 0 failed**。默认并行 `cargo test --workspace` 本地两次撞到既有 PATH 变更竞态（`server::v15_tests::handoff_...` 与 `qa_round5_tests` 同时改 process PATH）；该测试单独及 lib-only 并行运行通过，失败日志保留，不写成全绿。
- native/upstream/default clippy（1.96.1，`-D warnings`）、fmt、`git diff --check` 全部 exit 0。
- 两个 probe 均 `passed:true`：`owner_anchor_transport=inherited_fd`、`owner_keychain_disabled=true`、`invalid_capability_response_code=owner_anchor_mismatch`、`reattach_retains_shell_state=true`、`owner_frontend_admitted_processes=2`；legacy-live probe 旧 host graceful exit 0、接管 1 pane。debug binary SHA-256 `a7497ae4327b3e4eabdd7cebe3320cc165f04daca4c9a089d40233d34d63e2bf`。
- 证据：`research/herdr-191/inheritance/owner-anchor-*.log.gz|json.gz`、`validation.json`、`source-hashes.json`。

### 17.3 未验证与边界

- **macOS Keychain 用户在场交互未执行**：CI 与本地 probe 都用 inherited fd 注入 anchor 且 `VIVA_OWNER_KEYCHAIN=0`；真实“detach 后由新 TUI 经 Keychain 提示重新获得 capability”仍需独立 QA/Haisu 实测。代码已编译并接线，但不能据此宣称该路径已验证。
- Linux 新进程 reattach 明确拒绝且未在 Linux 执行；x86_64/Intel、release workflow、native 原地更新、人工 UI 仍未验证。
- 成员进程若主动运行 owner CLI，在 macOS 上可能触发 Keychain 提示；拒绝提示即得到 `owner_anchor_missing` 拒绝。用户批准提示属于用户在场授权，不是成员自行获得 capability。
- 未 merge、未 approve、未改版本、未打 tag、未发布；#191 仍开放，等待独立 QA 对新 head 的结论与 Haisu 的安装/UI 验收。

## 18. 2026-11-14 移除全部 Keychain 流程（初轮状态；合并／部署见 §18.3）

Haisu 的最终指令是：“把 keychain 有关的流程通通都去掉，我不需要这个流程。即便我要达到某个目的，我也不会通过keychain这个流程来达到我的目的。”此前同时明确允许 AI 控制 Viva，并否决把个人电脑的日常启动变成登录流程。本要求取代 §17 对 Keychain / 用户在场确认的产品选择，不删除或改写 §17 的历史复现与测试来源。原始需求和实施记录见 [#191 最新指令](https://github.com/zuohaisu/viva/issues/191#issuecomment-6861351266)。

本轮验收要求：

- 移除 Viva 的 Keychain 读写、FFI 和运行时依赖，不仅设置禁用开关；默认启动和独立新进程重新连接无 Keychain 密码框。
- CLI 控制和真实 TUI detach/reattach 均测试默认路径；不能继续只向两个测试前端注入同一继承凭据，再宣称用户默认路径可用。
- 不引入替代登录或人工凭据输入；本地控制能力不等于证明操作者是 Haisu，记录真实连接及已知成员来源。
- 明确本地同用户信任范围；保持既有显式成员 channel / execution / live grant 的有效性检查，以及仓库合并、发布等独立授权规则。不将本次产品要求解释为 agent 可自主合并或扩大父 grant。
- 不访问或清理用户已有钥匙串项目、不操作真实用户数据或活会话；历史研究证据保持原样。

当前实施分支 `agent/fix-remove-keychain-flow`，基线 `b6d50a14ede2b91ccef18ec6b06c5a49506da442`。M1 / #191 仍未退出。

### 18.1 PR #200 的实现与本地证据（head ba587a7，未合并）

- [PR #200](https://github.com/zuohaisu/viva/pull/200)，完整 head `ba587a7ea343eb7bff70b9213fc207c28665ef2a`；13 个任务文件，版本仍 `0.3.9`。删除 Keychain provider/FFI/开关和运行时分支；复用 host incarnation anchor，新增无交互的私有 runtime 文件、严格权限/属主/链接/内容检查及原子替换。controller channel 归属 `AgentCli`，事件来源 `local_runtime_controller`，明确 `human_presence_verified=false`。
- 两个 recorded-base RED：无继承 fd 的手动 host / 新 control 在 `b6d50a14` 因 `owner_anchor_unavailable` 失败（仅旧基线禁用 provider，避免访问用户钥匙串）；归属检查因原绑定为 `User` 而非 `AgentCli` 失败。最终 native lib **21 passed**、七个 native integration target **36 passed / 0 ignored**、完整 default workspace **625 passed / 1 ignored**；ignored 是已有真实 release 下载，不算通过。native/root clippy、root/imported fmt 和 diff check 通过；imported dependency 的两处 `Cell::skip` 既有弃用警告保留。
- 默认 PTY 与 `--legacy-live` 两个 probe 均通过，前端凭据注入为 false：真实普通启动、独立进程 pause/resume、输入输出、detach、新进程 reattach、同一 host / 保留 shell 状态；legacy 仍为已披露的降级导入，不声称无损。父助手独立复跑 21 个 lib 测试和两个真实 PTY 场景通过（仅将 fixture 根目录改到 session scratch，未改变认证、应用环境或断言）。
- 冻结 native binary SHA-256 `7596ffd005acaa0c23383e93381c87573c088c14c70b4f38a0f22c8200074f5c`，与两个 probe 一致；`nm -u` 无凭据存储 API 导入，`otool -L` 无 Security framework。父助手解析原始日志核对所有 suite 总数，并验证 35 份记录文件哈希；本地证据汇总 SHA-256 `0c94ac161b2c4bb48564ebbb17ed9cbc6b0934b47834f5bd6d55bf9086633eaf`。证据位于执行机器的 session scratch，不假称远端 CI artifact；命令与未验项见 PR。
- [PR CI 43486471757](https://github.com/zuohaisu/viva/actions/runs/43486471757) 已启动，当前尚未完成；预提交静态审查待回传，不代替独立项目 QA。完整 imported Herdr suite/clippy、Intel/Linux、安装及人工视觉尚未本地复跑；错误属主为 constructed stat fixture，非真实 chown。迭代失败和两个早期重用日志标签导致的原日志覆盖已在 PR 披露，不声称保存了不存在的原日志。
- Haisu 要求**先提交 PR，等其本人合并后**才发布 macair-server 的内部 `0.3.10`；不发 npm、不建 GitHub tag/Release。修复 PR 不改版本；之后独立发布源码副本的 owner 指定版本覆盖需留来源、真实 `--version` 和双架构验证。此刻没有 merge/release/部署，旧通道保持 `0.3.9`，用户钥匙串、数据、安装和活会话未操作。

### 18.2 ba587a7 静态审查新增 P2（待确定性复现／修复）

冻结 diff 的预提交审查确认：fresh frontend 取得 host A snapshot 后，若 host 已重启为 B 并原子发布 B capability，`load_runtime` 会以 PermissionDenied/stale_owner_anchor 拒绝 expected A；`embedding::owner_credential` 在读取阶段只重试 NotFound，因此直接退出而非走认证响应中的 stale-owner 恢复。endpoint supervisor 还可能据 PermissionDenied 进入 Attention。此时仅有静态因果确认，不冒充已运行的真实事故或测试复现；此前的同 host reattach / 顺序文件轮换测试没有覆盖该交错。

[PR 评论](https://github.com/zuohaisu/viva/pull/200#issuecomment-6862124780) 与 [#191 记录](https://github.com/zuohaisu/viva/issues/191#issuecomment-6862125384) 已明确暂勿合并，修复在同一分支推进：先确定性 RED，再仅在确认 live incarnation 改变时有界恢复，并继续拒绝不安全存储、畸形数据和未变化的错误凭据；CLI 同类入口一并核查。存储 write/sync/rename 故障的启动级覆盖是额外未验建议，不当作已复现缺陷。没有撤回无 Keychain 要求、没有部署或自行合并；旧 head 的通过证据仍只证明原覆盖范围。

### 18.3 内网 0.3.10 已发布（2026-11-16 UTC；部署验收，不是 npm release）

本节补充／取代上文的“未合并／未部署”当前状态，历史失败和旧 head 证据保留。Haisu 已合并 PR #200；main commit 为 `e6754e045798e0389f270fcf3934ab84b9d119f8`，[main CI 43686575364](https://github.com/zuohaisu/viva/actions/runs/43686575364) 的四项 job 均成功。按本次明确授权，在两个架构各自的 detached worktree 中仅覆盖 `crates/viva/Cargo.toml` 与 Cargo.lock 的 Viva 版本 `0.3.9 → 0.3.10`；相同版本补丁 SHA-256 为 `afc3f79acf920215343d2e8154b74503c351b1d4c98e3b72adf3a0cd5f7776f6`。不是源码原样构建，没有 npm、tag、GitHub Release 或仓库版本提交；NOTICE 如实记录来源和覆盖。

Linux `macair-server` 的 `/var/lib/viva-install/channel.json` 已原子切换到 dev `0.3.10`，两架构均是该源码提交。manifest SHA-256 `b8fdd85723a9db4dadc8fbb7b66aba414b9c057ed23f716cbf8beb1ad37f1a5f`；线上 install.sh 保持原样，SHA-256 `d35de885721ee4e237d3a670b116aaee2397ab68cd974ba191d68c1de3b68dca`。旧包保留，新包独占创建、不覆盖：

| 架构 | tar.gz SHA-256 | 安装后二进制 SHA-256 |
| --- | --- | --- |
| macos-arm64 | `862c289bcabe8ff9640d7d8a5993fa7f879ab1876bed930abee6b34b3d329b56` | `eaf804e9b46a5f582354c52d73d088bc9efacafcebf98650e7fb8f6fa07db699` |
| macos-intel | `e7915ac103af987ee6a78556234ed1ad9abc5c1027f7dedc482d7391d39364df` | `cffcb212be3c6cba481899ae0fee29c6104f692843d7f87a99fa361efbf3e36e` |

两台真机用线上原样安装器经真实 Tailnet HTTPS 先安装旧版、通过 staging 地址升级新版、切换后再从正式 `/viva/` 地址安装 `0.3.10`；逐项验证全部文件 hash／权限、wrapper、旧二进制备份、安装器不写指定 VIVA_HOME。安装后二进制的 canonical default PTY probe 两架构均 passed：真实裸启动、独立 pause/resume、detach／fresh-process reattach、同一 host、保留 shell 状态、没有认证注入，`credential_store_imports=[]`。仅操作私有 fixture，测试 host 按 PID／出生标识／argv 清理，不停止或升级用户活 runtime。Serve 的 `/viva/` 和既有 `:8443` 路径均保持 tailnet only，Funnel 未启用，发布锁已核实释放。

回退通道可用已核验的 `/var/lib/viva-install/channel.json.pre-0.3.10-e6754e04-20261116T165021Z`（SHA-256 `9cb3367e7e982f218a1609c95abc879067c775f4605211114dab25cb6a031bb0`）；安装器也有同后缀备份。恢复 manifest 不会回退已安装客户端或数据库。主证据位于执行机器 `/Users/hzuo/.hermes/profiles/oliver/cache/scratch/viva-publish-0310-20261116T165021Z/`（server receipt、两架构安装／PTY JSON）；前述空行解析、0755 fixture、Python 3.9 哈希 API 误用均为失败经历，不计为通过；最终使用兼容脚本与 0700 fixture 验收。README 仍有旧 Keychain 描述，未在分发包里私改文档；人工视觉、真实用户数据迁移、完整许可证审查未完成，不能据此次通道发布宣布 M1 或 #191 已退出。

## 19. 2026-11-16 UTC：P1 原生入口与领域命令收口（PR #202 开发交付快照；合并现状见 §22）

Haisu 同意将 P0–P5 记录到 [#191 固定进度评论](https://github.com/zuohaisu/viva/issues/191#issuecomment-6923508186)，并授权当前 dev 先完成 P1；P2/P3/P4 的工程部分可在接口约定后并行，P5 最终验收依赖稳定候选。Haisu 已安装内网 0.3.10 并确认打开无 Keychain；沿用 §18.3 的实际双架构安装证据，不重复部署，也不将它升级为本次新代码的安装验收。

[PR #202](https://github.com/zuohaisu/viva/pull/202) 从已合并 #200 的 `e6754e0` 开始；代码提交 `9937a1584a72c2c096f7c042b1c5c7098c8a54c2`，证据 head `a0ea3217825c7dbb0df1666c51b47b46fccc4cd3`。这是 **native 安装产物的 P1 开发交付**，不是 #191 全单完成或已安装的新版本。

### 19.1 已接与保留

- native 构建下 `viva` / `viva workbench` / `viva open <path>` 使用同一 Herdr renderer。`open/workspace` 复用 canonical Navigation 注册与选择，`.code-workspace` 的 tasks 等字段只作数据；新宿主用 Herdr 已有 detached-daemon 设置，不留在客户端的控制终端/session。
- 顶层 `server/start/status/dispatch/terminals/stop-terminal/pause/resume/shutdown` 接现有 native API。dispatch 仍经 live grant、intent、实际 pane/PID 确认；replay 只从当前 binding 补 live terminal locator。普通无 execution binding 的 shell 不由 `stop-terminal` 猜测停止。
- `brief/create-task/create-project/grant/result/events` 复用原领域/store 能力，不再被 blanket legacy-host gate 拦住。live native 写入检查 controller capability 并拒绝已知成员上下文；events 复用同一 durable feed query，不启动旧 Host 或应用迁移。
- raw `server.stop` 也经过 controller gate，并在 App 的既有串行队列中先结算 owned execution pane 再退出；不能走 standalone 的提前停止 fast path。退出与 report done 均不完成 Task。
- 未接通的 member/agent/terminal/scene/plugin/sync/recovery、remote bridge 和 `server-restart` 明确拒绝；有 store 时留固定拒绝事件，不启动旧 Host。成员自主操作为 P2，native 升级／恢复为 P3。
- P1 不宣称删除全部旧源码：non-native 开发构建、历史检查链与 legacy 数据/协议读取仍保留。native 安装产物没有旧 UI 入口；跨底座 fixture 使用固定 `e6754e0` 的真实 non-native binary，不加产品 legacy bypass。默认 Cargo feature 切换和完整 native root workspace 尚未宣称完成。
- README 修正过期 Keychain 描述与路由限制；不改版本、依赖 pin、素材或 frozen endpoint codec。新增 JSON workspace method/schema 是 additive。

### 19.2 实际证据，不替代独立 QA

本地是 **Intel MacBookPro14,3 / macOS 13.7.8 / x86_64**，不是 MacBook Air 或 ARM 新候选验收。固定原 Zig 0.16.0，native/imported Rust 1.96.1、root stable 1.95.0。

- 固定原提交 native binary SHA-256 `f1b0931433b18683679fc72f8782f303efa2c4030c690926536a8601f8fd2a37`：真实 native host 活着时，顶层 status 因 legacy 路由拒绝、exit 1。修复后相同场景及 CLI 实测通过。
- native 八 targets **42 passed / 0 ignored**（5 项新 public CLI 场景）；native module **25 passed**；完整 default workspace **47 targets / 625 passed / 1 ignored**，使用进程局部 Git master 配置、串行测试；完整 imported nextest **3726 passed / 12 skipped**。
- native/imported/default clippy、两套 fmt、diff check 通过；schema 官方生成／freshness 通过；audit **26 passed**；真实 native binary 的 Pi typecheck 与 **40 tests** 通过。
- 同一不可变候选 SHA-256 `515c5e2a98a42e36379716b271a6b25668077cc8229335528131fc0d6d52cb53` 的 bare/workbench/open/legacy-live 四份真实 PTY packet 均 passed，未注入 frontend credential；detach exit0、同 host、新进程 reattach 保留 shell 状态。open 额外验证物理 shell cwd、host 独立 session、原 workspace 文件未改且已选中；legacy host 实际交接后退出，仍标记 degraded import。
- 原始证据：`research/herdr-191/p1/validation.json`、lossless gzip 日志、packets、20 个 source hashes 和 evidence hashes。旧 Git main fixture 失败在固定 baseline 复现；screen blocked 观测超时根因未确定；自定义 target 路径触发旧 update fixture 假设、若干新 fixture 路径/权限/brief/邻居假设错误及 clippy 失败均保留，没有弱化断言或 skip。宽松 sk-pattern 命中实际为 fixture task UUID，已显式检查并记录；有限扫描不是全面 secret clearance。

当前 [CI 43924475865](https://github.com/zuohaisu/viva/actions/runs/43924475865) 正在执行，**不是 PASS**；独立 QA 尚未完成。ignored/skipped 项不是通过。未执行新候选 ARM/Linux/Windows SDK、完整 just check、最终包/安装、用户数据迁移或人工 UI；npm ci 报现有 3 项依赖漏洞，未改 lockfile 或自动修复。P0 的同 UID 本地信任范围继续有效，不声称人类在场或 OS 沙箱。

下一步：独立 QA 审 PR #202 当前 head，owner 决定合并；dev 核对 CI 并修本任务失败。P2–P5 保留在固定进度评论，#191/#187/M1 不关闭；无用户安装／活会话、Keychain、版本、发布或 worktree 生命周期操作。


## 20. 日常 CI 精简与手动完整检查（2026-11-17，#204）

**Owner 已批准，实施分支待 CI／QA／合并**。Haisu 在本次会话明确要求 alpha 前阶段优先反馈速度，批准“日常必要检查 + 手动完整检查”，并要求独立 worktree 实现。来源：[issue #204](https://github.com/zuohaisu/viva/issues/204)。本节修正的是后续检查频率，不删除 §7–§19 或历史失败／PASS／pending 的证据，也不改变 M1 阶段或退出要求。

调查基线为 [CI 43924475865](https://github.com/zuohaisu/viva/actions/runs/43924475865)：native-runtime 25m22s；两轮 native/imported Clippy 合计 9m21s；imported 全量测试步骤 8m02s，其中测试执行 255.808s、其余主要为编译。3726 passed、12 skipped；skipped 不算通过。缓存约 365MB 完全命中仍重编 workspace 源码。抽查 10 次成功 native job，中位数约 22m32s、范围 17m36s–36m25s；不是所有历史 CI 的总体统计。

批准的实施策略：

- PR／main push：保留 Linux Rust fmt/clippy/tests、acceptance tooling、Pi 类型检查和真实 CLI 契约、native admission/execution/control/CLI/worker binding 核心集成测试，以及一次真实启动／PTY／detach／新进程 reattach 冒烟。Pi 的真实 host 加载已包含在 npm test，不再单独重复运行。
- CI 手动 **Run workflow**（`gh workflow run ci.yml --ref <branch>`）：在日常检查基础上运行 native/imported Clippy、imported 完整 nextest／维护脚本、历史旧版二进制升级／兼容／故障矩阵及 legacy 继承。修改 imported 源码／依赖或升级／迁移逻辑时专项运行；没有定时任务，不删除测试或削弱断言。
- 纯 `.md` diff：workflow 仍触发并检查 diff，产品 jobs 不运行；手动完整入口不受文档分流影响。PR 按 merge-base 计算自身改动，push 按 before/head；代码删除或改名为 Markdown 仍运行产品检查。
- 执行配置以仓库 `.github/workflows/ci.yml` 为准；本地提交前检查和独立 QA／owner merge 权限保持原规则。遗漏或移出日常的项目标为未运行，不能据日常 CI 绿色宣称完整验证通过。

预期目标 5–8 分钟只是优化目标，尚无本实现的真实 CI 时间证据。[PR #205](https://github.com/zuohaisu/viva/pull/205)，head `3c65ba9`，已同步 main `dc7b974` 的 #202 新 native 契约；相对 main 只修改 workflow 和 AGENTS.md。静态 actionlint、9 个临时 Git 分流场景，以及完整入口保留原命令的比对已通过。[PR CI 43931602584](https://github.com/zuohaisu/viva/actions/runs/43931602584) 已通过 changes 6s、acceptance-tools 63s、Pi 73s、Rust 140s；native 尚未分配 runner，不能声明完整 CI 通过或给出 native 优化后的耗时。手动完整运行、独立 QA、owner 合并仍待记录。相关迁移／复用记录见 [[Transition-Record]]；交付和后续证据集中于 [#204](https://github.com/zuohaisu/viva/issues/204)。


### 20.1 固定 head 的实际结果（2026-11-17，PR #205）

[CI 43931602584](https://github.com/zuohaisu/viva/actions/runs/43931602584)，head `3c65ba9a5c8aed9035290834a66b1e5fb55b7d97`，**五项 job 全部 success**：changes 6s、acceptance-tools 63s、Pi 73s、Rust 140s、native-runtime **14m51s**（GitHub job 时间戳）。workflow 创建至完成 **19m33s**，包含 runner 等待。相对调查样本 native 25m22s，本轮缩短约 **41%**；只是一次不同 runner 的测量，不是稳定性能保证，**没有达到 5–8 分钟目标**。

Native 日常真实执行 25 项 admission/lifetime（执行 0.27s）、六个 integration targets 共 34 passed、native binary 的 Pi 契约与一次真实 PTY 启动/detach/新进程 reattach。日志确认完整专属步骤均按策略未执行：native/imported Clippy、历史 source 构建/继承、imported nextest/维护和额外入口 probe。首轮 test 编译 **10m01s**、integration 编译 **1m20s**；精简后主要剩余瓶颈是编译，不再归因为运行整个上游套件。手动完整入口本轮没有实跑，只验证 actionlint／事件条件和旧命令保留；未执行项不能算 PASS。

最终 head 的本地 `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=init.defaultBranch GIT_CONFIG_VALUE_0=master cargo test --workspace -- --test-threads=1` exit 0：47 suites、625 passed、0 failed、1 ignored，doc-tests 0；ignored 的真实 release 下载未运行。原始本机默认 main 的测试失败，以及主分支同步期间产物/源码不匹配的 rustdoc 失败均保留在任务 scratch，不升级为通过；只有合并后固定 head 重跑用于本次成功证据。actionlint 1.7.12、9 个真实临时 Git 分流场景、完整命令保留比对、最终 diff 检查均通过。

本节补充并取代 §20 的“真实 CI 尚待执行”现状，不改写当时记录。Haisu（GitHub actor `zuohaisu`）已于 2026-11-16 19:13:15 UTC 合并 PR #205，merge commit `52f23cc0c1fc0f84164ebf0c70423b158f138a66`；对应 [main CI 43937044115](https://github.com/zuohaisu/viva/actions/runs/43937044115) success。GitHub PR 无 review 记录，不能据此声明独立 QA 已完成。文档-only GitHub 实跑、手动完整运行、人工／安装验收未据此宣称完成。变动文件仅 workflow 和 AGENTS.md，版本、产品权限与用户数据未改。后续编译优化不在本 PR；当前 M1 阶段不变。

## 21. Native 协作升级与安装事务首段（#201，PR #206，未完成整单）

[PR #206](https://github.com/zuohaisu/viva/pull/206)，head `f825b6e7c8f73470b0611895c496ef214acaeb44`，在指定 `native-runtime` worktree 开发，已整合 #202 与 #205 的 main `52f23cc`。这是对既有升级记录的**扩展**，不是把历史冷恢复或 fd handoff 的通过转成当前全部升级通过；M1、#191 与 [#201](https://github.com/zuohaisu/viva/issues/201) 均未退出。

- 复用 Herdr 原 fd/prepared/commit/rollback、App 串行队列、endpoint supervisor、Viva 本地 capability/OS peer 与出生身份、exact-schema Store。新增 glue 只负责 owner admission、启动时构建 hash、安装归属、接管后核验及失败分类；不造进程管理平台。没有 SSH 时的旧前端原本在 handoff 通知后退出，本轮复用已有 supervisor 支持本地 workbench 重连。现有前端代码不 reload，仅兼容协议重新协商。
- 线上 installer 原文经只读取得，SHA-256 与 #201 一致；其派生实现纳入 `packaging/install.sh`，保留 HTTPS/channel 来源，补 Mach-O CPU/checksum、备份、预检、激活、并发锁和可确认的文件回退。没有 runtime 就不启动 daemon；回退前必须确认原 generation 仍实际服务，提交后结果不明则保留目标文件/备份并报错。目录备份不是数据库备份；没有 DB migration/restore。`viva update` 激活失败改为非零，未偷接 dev 源。
- **兼容限制仍是未完成项**：线上 0.3.10 及更早 native host 没有协作协议，在替换文件前拒绝；本 PR 没有把这些活实例自动升级。活 canonical member execution/credential 转移未接，提前拒绝且不打断旧任务；shell background job 不冒充 AI agent transfer。native npm 拒绝；稳定 GitHub 入口虽共享 activation helper，但尚无 dev installer 的完整自动文件回退事务。
- 实测：固定 `e6754e0` 的真实 native 旧进程，经原线上 installer 在隔离 HTTPS fixture 重现文件更新而 host 不变；该本地 source build 为 0.3.9，未套用 owner 内网 0.3.10 版本覆盖。ARM64 安装入口验证新/重复安装不启 daemon、兼容 protocol-1 开发构建的实际 host/hash/旧 host 退出、原前端 I/O、shell variable/background job、detach/fresh reattach。下载/校验/平台失败、并发、跨 home/安装拒绝、receiver readiness 失败后旧二进制与旧 runtime 服务恢复均通过。旧开发前端可能暂留已退出 host 的 zombie 等待父进程 reap，packet 如实区分，不称活 host。
- default workspace **625 passed / 1 ignored**（串行重跑）；native module **25 passed**，九个 native targets **47 passed**；imported **3726 passed / 12 skipped**；三套 clippy、两套 fmt、脚本语法与 diff 检查通过。ignored/skipped 没有执行证据。早先 default 两线程 idle reconnect 的 InvalidInput 原因未定，失败保留。完整 native-feature 根 suite 在既有 legacy_migration 调旧 `terminal create` 测试失败，同一测试在未修改 `dc7b974` archive 原样复现；未删断言或 skip，不写 full-native 根套件通过。
- 原始 packet、命令与成功/失败日志：[research/herdr-201/upgrade](https://github.com/zuohaisu/viva/tree/f825b6e7c8f73470b0611895c496ef214acaeb44/research/herdr-201/upgrade)。这些是 source-built validation archives，不是最终发布包。Intel 真机最终安装、用户数据迁移、人工视觉和独立 QA pending；线上 installer/用户 runtime 未操作，无 Keychain、应用认证预注入、版本修改、发版或自合并。

当前 [daily CI](https://github.com/zuohaisu/viva/actions/runs/43940982301) 与 [手动 full CI](https://github.com/zuohaisu/viva/actions/runs/43940978118) 均已触发，尚未取得结果，不称 PASS。后续由独立 QA 审当前 head、owner 决定合并；#201 保留未完成验收。

## 22. #203 当前代码／文档／验收核对（2026-11-16 UTC）

这是对以上历史段落的**状态修正与当前索引**，不重新批准架构、不改写旧测试或 QA。代码固定为 main `dc7b974ec79a3f87f19bf26f5f17f0c23659cb03`：PR #199 已合并 `b6d50a14`，#200 已合并 `e6754e0`，#202 已于 2026-11-16T18:38:32Z 合并 `dc7b974`。#191 在 GitHub 已由 owner 于 2026-11-15 关闭；本页更早的“open／待合并／未部署”仅保留为当时状态，不用 issue 关闭或合并反推独立 QA／最终安装／人类视觉 PASS。#187 仍 open，M1 未退出。

| 当前声明 | 源码／实际证据 | 边界或后续 |
| --- | --- | --- |
| native entry 与领域路由已接 | `main.rs` feature 分支、`native_runtime/cli.rs`、§19 的真实 binary/PTY 证据；#202 已合并 | 裸 Cargo default 仍编译 legacy；native 不回退旧 UI。不继承旧绿色结论到任意新包 |
| 无 Keychain 本地控制 | `native_runtime/owner_anchor.rs` 私有 runtime 文件和 process-bound admission；#200/§18.3 | 不证明人类在场、不防同 UID 任意程序读取同账号文件；显式成员请求仍须 live grant。历史 Keychain 方案已 superseded |
| 顶层 native 控制可用 | `server/start/status/dispatch/terminals/stop-terminal/pause/resume/shutdown`，store-only 领域操作与 canonical workspace | `stop-terminal` 只操作本 host 绑定 Execution 的 pane；普通 shell 不猜测停止。未接通 agent/terminal/scene/plugin/sync/recovery/handoff/server-restart 仍拒绝 |
| 可从兼容旧 Host 继承 | `legacy_import.rs` + 原 handoff protocol 2，§16 和 §19 固定旧 binary 测试 | 活 PTY/PID 及部分屏幕保留，但 cwd/layout/terminal id/agent/worktree 等为降级；不是 native→native 自动升级 |
| native→native 运行态升级未完成 | `update/mod.rs::restart_running_server` 对 native 只提示磁盘安装完成、旧宿主仍运行；server-restart 拒绝 | #201 负责完整安装、自动切换、新 host 就绪、客户端恢复、并发与失败回退；需求不降级为用户手停 |
| 脱敏并非全出口覆盖 | `embedding::constrain_config` 强制关闭 pane history；`persist/io.rs` 直接序列化 native session metadata；member report 只明确覆盖其 credential 脱敏 | 不宣称所有落盘文件一律脱敏／0600；全成员 effects、审计／恢复／日志等 coverage 仍为 P2/P4；本次未复现秘密泄露 |
| native 构建已进入 CI/release wiring | `.github/workflows/ci.yml` native job，`release.yml` 显式 `--features herdr-runtime`，Rust/Zig pins | 当前 wiring 不是历史稳定版包内容，也不是最终发布验收 |
| 包义务仍未闭环 | release tar 增加 Herdr LICENSE/NOTICE/简短 SBOM；`prepare-packages.py` 只复制 binary/template | SBOM 的 Ghostty Apache 标签与 imported MIT LICENSE 不一致；npm 没有继承 tar notices；完整依赖及实际 payload 仍 P4，不把源树 notices 当成法律 clearance |

公开 GitHub/npm 最新仍 `0.3.9`（tag `ab7feac`）；内网 `0.3.10` 来自 `e6754e0` + owner 版本覆盖，并未包含 #202 的新命令。§18.3 的真实安装证据不自动证明 main `dc7b974` 的安装／UI。新包发布仍需 owner 指定版本的授权。渠道出处见 [[Releases]]。

**并行 CI 更新已核对**：随后 #205 合并为 `52f23cc`，只改 workflow/AGENTS，不改本节实现代码。本次 worktree 已同步；完整旧配置 main run [43930970392](https://github.com/zuohaisu/viva/actions/runs/43930970392) 与新日常 main run [43937044115](https://github.com/zuohaisu/viva/actions/runs/43937044115) 均 success，后者不代表手动完整矩阵已运行。§20 的批准与早期 PR pending 证据保留；当前执行范围以仓库 workflow 为准。#201 的 PR #206 仍 open，不把其中未合并代码当作当前能力。

**#203 本轮隔离验证**：在 Intel macOS 13.7.8，以 Rust 1.96.1/Zig 0.16.0 实际构建 release feature binary，SHA-256 `b9e18bcd00bf5abf11a8465eba1553aec3ba9df598490fb9978f8290c9c21111`；产品源码与 `dc7b974` 相同（已同步的 `52f23cc` 仅改 CI/AGENTS）。README 的 native 构建及临时 `cargo install --root` 通过；test-package recipe 运行后，用临时 loopback HTTP 和独立 HOME/VIVA_HOME 执行文中的 install.sh，缺 base／坏 checksum 正确拒绝，正常及重复安装通过，72 个文件逐项一致；安装后的 init/doctor/export、server/status/pause/resume/shutdown 与未接通命令拒绝已实际检查。安装后二进制的 bare/workbench/open 三组真实 PTY probe 均 passed，detach exit0、同 host／新进程重连保留 shell 状态，未注入 frontend credential，credential-store imports 为空。15 个 shell fenced blocks 语法及本地链接检查通过。初次构建用了已不存在的旧 scratch Zig 路径而失败；后从官方源下载同一 pin 并验证原 hash 后成功，未修改依赖／测试。既有两项 imported deprecated 警告保留。以上不是 Tailnet 部署、公开发布、native 升级、ARM/Linux、真实模型会话、完整 suite 或人工 UI 验收；完整 suite 本地未运行，docs-only PR 的 diff check 也不算产品 PASS。原始日志、fixture 包与 JSON 存于执行机器 `/tmp/viva-203-validation/`，命令和证据摘要回 #203，不假称已上传远端 artifact。

#203 只调整 README、npm/upstream/notice 文案及 Wiki 事实索引；验证与交付链接集中回该 issue。当前架构映射见 [[Transition-Record]] §5.1（不是替 #149 交架构评估图）。仍需补 P2、P4/P5 等证据的部分不因本次文档修正而 PASS；#191 的行政关闭不由本任务擅自撤回，后续归属由 owner 处理。

### 20.2 合并后与文档分流证据补充（2026-11-17）

Owner 合并 PR #205 后，[main CI 43937044115](https://github.com/zuohaisu/viva/actions/runs/43937044115) 五项 success；native 16m32s，进一步说明 14m51s 是单次结果而非稳定时长承诺。随后 main `f4c0c0b08569a4a13c02b8825d406a8b137b7ba0` 只修改 CONTRIBUTING.md、README.md、THIRD_PARTY_NOTICES.md、packaging/npm/README.md 与 upstream/README.md，[CI 43999784411](https://github.com/zuohaisu/viva/actions/runs/43999784411) 的 changes **10s success**、四个产品 jobs **skipped**，workflow success。这是预期文档分流的真实执行证据；skipped 不冒充产品测试 PASS，也不影响之前 code CI 的真实通过。

本段补充并取代 §20.1 的“文档-only GitHub 未验”现状。手动完整入口仍没有本任务的实际运行证据；PR 无 GitHub review 记录，不宣称独立 QA 已完成。开发 task worktree 原路径 `/Users/zuohaisu/Documents/code/viva/worktrees/streamline-ci` 在收尾核对时已不存在，本 agent 没有删除／清理该 worktree，也未执行 PR 合并。

## 23. PR #206 独立 QA 后修复（#201，dev 完成，当前 head 待复审）

独立 QA 对 `f825b6e` 给出“需要修改”，不把既有 installer PASS 或绿色 CI 当作可合并。修复提交 `ec961c710074564593da13a4477c1937ef209e0e`；随后仅整合 owner 已合并 #207 的文档基线并解决 README 冲突，当前 [PR #206](https://github.com/zuohaisu/viva/pull/206) head `37172cda977fd80b933140463a9558dcb1593593`，非 Markdown 产品源码与已验证的 `ec961c7` 逐字节相同。以下为对 §21 的**修正／扩展**，不覆盖旧失败或 QA 结论；独立新 head 复审仍 `QA_PENDING`，未 merge/approve/发版。

| QA 项 | dev 判断、修复与实际证据 |
| --- | --- |
| F1 stale socket 阻断安装 | 成立，在原 head 真二进制复现。只有明确 connection-refused/not-found/not-connected/non-socket 才算无监听，检查两个 native 端点，保留原端点且不启动 daemon；symlink/不安全属主/权限错误/超时/部分端点仍监听继续拒绝。补真实 CLI、Rust 和 HTTPS installer 回归；权限 errno 分支另有 constructed unit，不冒充真实跨 UID 测试 |
| F2 files current 漏激活 | 成立，用相同 package version、不同真实 build/hash 的 host/installed binary 与真实 `viva update` 复现 exit0 而旧 host 不变。现在无下载也检查／激活已安装构建；`--no-restart` 后正常更新切换目标 hash，成功后的重复调用保持同 host；故障注入后的 no-op 重试仍尝试激活、明确非零且旧 host 可服务 |
| F3 无操作也要求可交接 | 成立。预检移到确定实际换文件之后、写文件之前；已证明运行同一 image 的无操作不要求停止活 work。真正 installer `--check` 仍严格 gate。单位测试验证 callback 顺序，真实 active canonical execution 不被 no-op 中断 |
| F4 没前端仍称恢复 | 成立。输出 `previous_frontend_count=0` / `no_previous_clients`，控制端实际验证单列；headless 真 host 升级回归通过 |
| F5 首次按路径 hash 窗口 | 从待验证变为**已复现**：任务私有 dylib 在 Rust main 前 SIGSTOP，原子替换同路径文件再继续，旧 head 的实际旧进程上报了新文件 hash。最终复用 File/libproc/dyld：Darwin 用内核 mapped-vnode device/inode 校验待 hash 的同一打开 descriptor；Linux 用 `/proc/self/exe`，再检查 hash 期间元数据稳定。不是仅提前缓存，也不依赖可被复制的 Mach-O UUID。byte-identical 同 UUID 的另一 inode 仍拒绝；C fixture 编译官方 SDK sizeof/offsetof 断言。新启动不匹配在服务前拒绝，不假造 already_active；不是同 UID 恶意程序沙箱或内存内容证明 |
| F6 native update 缺测试 | 缺口成立，新增 `native_update.py`：系统 curl 和固定官方 release URL 保留，仅在私有 TLS CONNECT fixture 替换 metadata transport，不改产品更新源，不注入应用凭据。另须修正时点：旧 head 的 [full run 43940978118](https://github.com/zuohaisu/viva/actions/runs/43940978118) 已实际完成、installer step success，artifact 中 macos-intel 安装进程 packet passed；daily 的 skipped 不等于 full 未跑。旧 full 不能替代新 head 的验证 |

本地 default **628 passed / 1 ignored**；native module **26**、mapped-image **2**、九 native integration targets **49**、update units **15 passed / 1 ignored**；default/native clippy、两套 fmt、脚本语法／YAML／diff 检查通过。真实 CLI updater 和 HTTPS installer（新增 stale socket/普通文件端点）全部回归通过。ignored 真实 release 下载未执行；未重跑无相关源码改动的 imported standalone 全套，仍由手动 full CI 执行。中途 deprecated bindings、路径 alias 与一次 replacement-surface 前过早输入的失败保留；没有 suppression、删断言、命令重发或扩展输出 deadline，不承诺交接窗口输入会被缓冲。

证据：[research/herdr-201/qa-206](https://github.com/zuohaisu/viva/tree/37172cda977fd80b933140463a9558dcb1593593/research/herdr-201/qa-206)，包含原 head 失败／新实现通过的真实 binary SHA、命令、日志和源码 hash。源码和用户数据／版本／发布源边界未扩大；native npm 活 host 的包替换仍拒绝，重试已安装 binary 的 activation 与包替换分开。#201、真实 0.3.10 活实例兼容、完整 package rollback、成员 transfer 与最终包／用户数据／人工 UI 的原未完成项保留，#191 行政关闭状态不改。

当前 head 的 [full CI 44000839724](https://github.com/zuohaisu/viva/actions/runs/44000839724) 已重新触发，尚未完成；先前 `ec961c7` full run 因整合 #207 文档后被新 head 取代而取消，不计 PASS。下一步由独立 QA 仅针对 `37172cd` 重跑 F1/F2/F3/F4/F5 与 installer，核对 current-head daily/full 实际日志后给结论；dev 不自行宣称 QA 通过。

## 24. P2 第一段：进程绑定 dispatch/handoff 与指定持久化出口（2026-11-17 UTC，PR #208）

这是对 §19 / §22 的**开发候选扩展**，不是将未合并代码写成 main 能力。[PR #208](https://github.com/zuohaisu/viva/pull/208) head `c3fc95d74c4cd73088c585b1f6b6e7cd86b395ba`，实现 `c13ca6a`，整合已合并 #205/#207 为 `b4d5463`；没有混入 #206。Haisu 在 P1 合并后授权继续 P2；#191 仍行政 closed，不擅自重开，也不将 P2 全部勾完。固定总进度仍在 [原评论](https://github.com/zuohaisu/viva/issues/191#issuecomment-6923508186)。

### 接点与实际语义

- `viva.member.effect` 只开放 dispatch/handoff。Unix socket PID/UID、排队时 OS lifetime 是 server-installed、serde-skipped 数据；执行时复核进程未变、确为 host-issued execution 的进程或后代，再用 channel/worker credential、canonical attribution 和当前 grant 授权。未绑定及未知操作拒绝并审计，不通过 controller bootstrap，不信任 JSON role/member/task 声明。
- 派发复用 `TaskRegistry::prepare_member_dispatch`、原生 App queue/spawn、PID/start-marker confirmation/LaunchSpec/replay。目标 grant 必须在源 grant 的授权链内，整链到 root 均 live，Core 仍负责出生时不扩权；最多 64 节点，超限拒绝。`native_member_dispatch_prepared` 明确仅证明 preparation，不是 spawn 成功。
- handoff 使用绑定 execution/member/task；最大 64KiB，原样重放返回同一事件。幂等 key 来自**脱敏后** claim，不留 raw summary 的离线字典指纹。事件保留实际 peer/channel 与 grant 来源，brief 展示为 `member_handoffs`，不是 User/QA result、Task done、memory 或连续 Self 的证明。
- `native_runtime/persistence.rs` 只是已有 Redactor/ByteRedactor 的薄适配：secret 文件启动时加载、不热更新；登记当前 runtime capability 与保留的 worker credentials，撤销后仍脱敏。session 在 tmp/final 写前、trace 在 rotation/write 前、LaunchSpec argv、report/handoff/brief 自由文本先脱敏。修复短配置 secret 是长 credential 前缀时的尾部泄露，逐个 streaming split 回归。
- **不是全盘清洗**：只保护指定 sink 新写入，不回写旧日志、原始配置/任务事实、credential ledger 或 harness 文件；raw interactive PTY 字节不变，pane history 仍强制关闭；其共用 JSON writer 接点已保护，但启用 history 的路径未验。没有新 scheduler、PTY owner、store、登录或 Keychain 方案。

### 实测、失败与尚未完成

固定 pre-fix `dc7b974` binary SHA `515c5e2a98a42e36379716b271a6b25668077cc8229335528131fc0d6d52cb53`：当前同一 snapshot 测试确实泄露、同一成员场景明确拒绝旧入口，两项 RED；同 commit 的原 redactor 源码与同一新增回归也 RED，未修改 main 制造失败。最终私有 native binary SHA `8702657e9f745452a48eca4ecbdedc69e24f236c77f2b826db9e802bc79da50b`，Intel macOS 13.7.8 / Rust 1.96.1 / Zig 0.16.0：default workspace **626 passed / 1 ignored**，native 专项 **46**、module **27**、最终合并后 member/redaction **4**，Pi type/真实 host-load/CLI **40**；imported nextest **3727 passed / 12 skipped**；default/native/imported Clippy、fmt/diff、26 import audit 与 YAML/daily-full 分流检查通过。18 次真实成员子进程负向请求拒绝，未增加 controller admission 或负向 launch intent。真实 autospawn/PTY/detach/fresh reattach/pause/resume 通过，不是人工 UI。

首次 default 全套在 legacy restore 等待 resume-output 超时；原样单项与完整串行重跑通过，**根因未定**，不称已证明 pre-existing。中途 SQLite JSON path / Clippy 失败均保留，未削断言/延长时限。完整命令、binary/source hash、全部成功/失败原日志：[research/herdr-191/p2](https://github.com/zuohaisu/viva/tree/c3fc95d74c4cd73088c585b1f6b6e7cd86b395ba/research/herdr-191/p2)。imported 全套后另补 missing-launch refusal audit，旧运行不冒充当前 head full CI。

当前 head [daily CI](https://github.com/zuohaisu/viva/actions/runs/44007163422) 与依 imported-source 规则触发的 [full CI](https://github.com/zuohaisu/viva/actions/runs/44007187797) 尚在执行；独立 QA / owner merge / main CI 均 pending。**P2 prompt/wait/terminal-control、真实 Pi/model 闭环和全出口收口仍未完成**；P3/#201/#206 生命周期与成员转移另行交付，P4/P5、ARM 当前候选、最终包/实装/用户数据/人工 UI、ignored/skipped 都不能因本 PR 标 PASS。M1 不退出，不发版、不改版本、不操作用户 runtime 或删除 worktree。复用／缺口与当前阶段交叉索引：[[Transition-Record]] §6、[[Roadmap]]。
