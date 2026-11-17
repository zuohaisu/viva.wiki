> **Provenance** — Migrated 2026-10-06 from `docs/architecture/viva-transition.md` @ zuohaisu/viva@871a00a · 迁移自主仓库该文件；正文相对链接已改为 Wiki 链接，原始状态/日期/作者行保留，原文以 Git 历史为准。

# Viva Architecture Transition — 多成员协作改造记录

Status: **authoritative**（2026-09-27，取代本文 2026-09-27 早先的 Ticket Autopilot 过渡版本）。

本文的 Python 与 Rust 未迁移说法是 2026-09-27/28 历史基线；Python 运行时现已退役。当前实现映射见 §5.1，交付与验收见 [[Roadmap]] / [[Herdr-Viva-Integration]]；§12 保留当时的裁决来源。§6 是逐次追加的复用记录，各行的“未接／open”只描述该实现轮，不能替代当前状态。

本文记录两件事：**（A）** 仓库从 "Ticket Autopilot 作为保留子系统" 迁移到 "个人 AI 协作系统" 的边界变更；**（B）** 旧子系统的能力清点、复用点与退役清单。代码变更以本文为索引，[[ADR-0006]]–[[ADR-0010]] 是边界决策本身。

## 1. 产品边界的两次变化

```text
最早：Ticket Autopilot = Product
      (Plane ticket → 隔离 worktree → Developer → checks → 独立 QA → 有界修复
       → owner 授权 → 本地 commit；localhost Web 控制器)

上一轮（已作废）：Viva = 单 Resident 的持续性层；Ticket Autopilot 作为保留的
      Delivery Automation 子系统继续存在（ADR 0004）

现在：Viva = Haisu 的本地优先个人 AI 协作系统（ADR 0006）
      - 多个持续存在的 AI 成员（Resident），职责由 Role 配置
      - 模型（Engine）与执行工具（Worker）是可替换绑定
      - Task 是意图；Execution 是一次真实执行并固定自己的归属与授权
      - Ticket Autopilot 已退役（ADR 0008）：只保留三个被证明仍有用的能力
```

核心本体不变量（任何设计都必须保持）：

```text
Resident ≠ Role ≠ Cognitive Engine ≠ Worker ≠ Execution Session
Workspace ≠ Project ≠ Repository ≠ Worktree ≠ Task
raw event ≠ experience ≠ memory ≠ self-model ≠ identity
Session dies. Resident persists.
```

## 2. 旧子系统的能力清点（删除前的地面实况）

`src/ticket_autopilot/`（约 8.3k 行）当时包含：Plane 连接器与票务契约/就绪门槛、prompt resolver 与 planner adapter、固定 Developer→checks→QA 修复循环、run manager 与 run events（run schema）、localhost Web 控制器与静态资源、YAML engine（cli/llm/script/mock drivers + guardrails）、AgentCatalog、development verifier、process output 流、agent session ledger、worktree 服务、delivery policy、脱敏函数。

Viva 当时的真实依赖只有三处（外加一处文字引用）：

| 依赖点 | 结论 |
| --- | --- |
| `services/git_worktree.GitWorktreeService` | 仍需要 → 搬到 `viva/worktrees/service.py` |
| `services/run_events.redact` | 仍需要 → 搬到 `viva/core/redaction.py` |
| `services/delivery_policy`（owner 授权部分） | 仍需要 → 搬到 `viva/permissions/authority.py` |
| `workers.json` 注释里的 "AgentCatalog" 文字引用 | 改写为数据说明 |

## 3. 复用 → 原地搬迁（能力与验证一起保留）

| 能力 | 新位置 | 保留的验证 |
| --- | --- | --- |
| Worktree 隔离（受保护分支护栏、argument-only git、owner 授权 push） | `viva/worktrees/service.py` | `tests/viva/test_worktree_service.py` |
| Secret redaction（键名掩码 + token 形态 + known secrets，含日志文件回写） | `viva/core/redaction.py` | `tests/viva/test_redaction.py` |
| Actor-aware owner 授权 + 诚实交付判定（READY/QA_PENDING/TECHNICAL_BLOCKED…） | `viva/permissions/authority.py` | `tests/viva/test_permissions.py` |

搬迁是**逐字保留语义**的：这些是仓库里被证明过的部分，本轮没有重新发明。

## 4. 退役清单（删除，不迁移）

代码：`src/ticket_autopilot/**`（Plane 连接器、票务契约与门槛、固定流水线、Web 控制器、YAML engine、AgentCatalog、run manager/run events、ticket CLI、reference 目录）、`start-ticket-autopilot`、`ticket-controller` 脚本入口、`tooling/spec_to_issue.py`。

测试：`tests/test_*.py`（18 个文件）、`tests/integration/`、`tests/unit/`、`tests/fixtures/`。

文档：`docs/closed-loop-workflow.md`、`docs/manual-pilot-checklist.md`、`docs/run-event-schema.md`、`specs/`（Ticket Autopilot PRD / v0.1 Specification / agent-ready ticket template / architecture graph）、`overview.md`。

**没有删除的历史**：

- `~/.ticket-autopilot/` 运行状态：Viva 不读、不写、不迁移、不删除；
- 旧运行证据仍留在仓库：`qa-verdict.json`、`tasks/`（AIO-* prompt 与 verdict 归档）、`logs/goal-drift.md`；
- 旧决策以 Superseded + 原因保留（ADR 0001–0005）；
- 被删除的文件在 git 历史与本文的记录中可追溯。

## 5. 历史架构：2026-09-27 Python `src/viva/`

以下模块树、依赖方向及 §7 JSON 文件布局保留为历史快照，不是现行产品目录。Python 运行时已随 V13 退役；不要据此重建 `context.py` 或三份 JSON 配置文件（配置形态待决定仍见 #112）。

```text
src/viva/
  core/         paths(VIVA_HOME) · 原子私有 JSON 存储 · ids · errors · redaction
  residents/    AI 成员（identity + role + engine + tools）· roles/engines 目录（配置数据）
  permissions/  权限词汇 · actor-aware owner 授权 · grant ledger（委派边界）
  workspaces/   Workspace 注册表与当前选择
  projects/     Project（Workspace 内的项目）+ repositories 绑定
  worktrees/    service（隔离）· discovery（只读）· location（谁需要 worktree 的策略）
  tasks/        Task 注册表 · handoff brief（目标/约束/尝试/产出/未完成）
  executions/   执行注册表（归属、状态、并发、停止、恢复）· runner（真实进程）
  server/       控制面：dispatch / status / result / stop / grant / recover
  knowledge/    个人记忆 · Self-Model 候选 · 项目知识 · 团队知识 · 技能（+ 复用证据）
  github/       只读 GitHub 关联（gh CLI）：issue / PR / checks / reviews 证据
  experience/   append-only experience journal（secret-redacted）
  runtime/      会话指针
  cli/ tui/     两个 surface，共用同一个 composition root（`viva/context.py`）
```

依赖方向：

```text
cli / tui  →  context  →  {residents, permissions, workspaces, projects, worktrees,
                           tasks, executions, server, knowledge, github, experience}
server     →  executions + tasks + residents + worktrees + knowledge + github
core       →  stdlib only
```

**没有任何模块再依赖 `ticket_autopilot`。**

### 5.1 当前 Rust/native 实现映射（#203，main `dc7b974`）

这是代码映射，不取代 #149 的软件架构图评估交付，也不新增架构裁决。

| 边界／事实 | 当前代码与位置 |
| --- | --- |
| 人的终端内的客户端 | `crates/viva/src/main.rs` 解析 Viva 命令；启用 `herdr-runtime` 后 bare/workbench/open 进入 `native_runtime.rs`，直接调用 `upstream/herdr/src/embedding.rs` 的 Herdr renderer，不执行外部 herdr binary |
| 常驻宿主进程 | 同一 binary 的 `viva runtime server`；导入的 headless server 持有 native VT/PTY和两类 socket，客户端 detach 不结束宿主；自动启动复用原 detached-daemon |
| 领域桥 | `native_runtime.rs` 实现 `DomainServices`；`native_runtime/cli.rs` 映射顶层控制、canonical workspace 与 durable events，复用 `tasks/`、`authority/`、`members/`、`workspaces/` 和 Store；不创建旧 Host 来复用领域逻辑 |
| 权威状态 | `$VIVA_HOME/viva.db`：成员、绑定、Task/Execution、grant、知识及事件（实际路径由 `foundation/paths.rs` 定义）；harness 原始 transcript 保留自身来源，不拿 pane 屏幕猜任务完成 |
| native runtime 文件 | `$VIVA_HOME/runtime/workbench/` 下的 config/session 与 `herdr.sock`、`herdr-client.sock`；`$VIVA_HOME/runtime-capability/owner-anchor` 为私有本地 capability。运行日志包括 `native-server.log`；capability 不证明 Haisu 本人在场，也不是同 UID OS 沙箱 |
| 真实执行 | canonical prepare/confirm/LaunchSpec → 原生 pane root process/PID/start marker → canonical exit；member report 仍查真实进程绑定和 live grant；退出／done 报告不自动完成 Task |
| 保留的旧实现 | `server/` 的 legacy Host/protocol、`terminal/` 的旧 PTY/handoff primitives、`tui/` 的旧 renderer/scene readers，服务 non-native 开发、固定旧 binary fixture、历史数据读取；不是 native 安装版的 UI fallback |
| 独立会话宿主 | `harness/pi/` 和 `extensions/pi/` 为 Pi 上下文与工具集成；native 全成员 effects 尚未接通，不能把 SDK 注册或裸启动等同于真实 Pi 派发通过 |

默认 Cargo features 仍编译 non-native 开发版本；`--release` 本身不启用 Herdr。native 源码构建需 `--features herdr-runtime`、嵌套 Rust pin `1.96.1` 和 Zig `0.16.0`；发布 workflow 已选该 feature，不代表公开稳定版 `0.3.9` 包含它。内网 `0.3.10` 只含 `e6754e0` 加 owner 版本覆盖，不含 #202。当前构建／命令和升级矩阵见主仓库 README 与 [[CLI-Update-Validation]]。

**P2 开发候选补充（2026-11-17，PR #208；尚未合并）**：`native_runtime/member_effects.rs` 连接实际 peer/lifetime 与 Core channel/credential/grant，dispatch/handoff 复用唯一原生 App spawn/confirm/replay 与 canonical events/brief；`persistence.rs` 仅适配已有 Redactor/ByteRedactor 到 session/trace/LaunchSpec argv/报告/brief 的指定新写入。main 的原有缺口不因此改为完成，prompt/wait/terminal-control、完整出口与 P4/P5 仍待办。源码、真实进程正负证据和全部边界见 [[Herdr-Viva-Integration]] §24 / [PR #208](https://github.com/zuohaisu/viva/pull/208)。

原生 session metadata writer 直接序列化，不具备“所有持久文件一律脱敏且 0600”的通用保证；未接脱敏的 pane history 强制关闭。全入口成员 effects／落盘脱敏、native restart/reconcile、最终包和人工验收仍有差距。#191 在 GitHub 已 closed，不由行政状态推出这些全部 PASS；升级继续 #201，整体状态见 [[Roadmap]] 的 #203 当前核对。此次记录不重开旧单、不改变 M1 退出门。

## 6. 每个新组件：先查已有能力，再补真实缺口

| 新组件 | 检查过的已有能力 | 真实缺口 | 结论 |
| --- | --- | --- | --- |
| herdr 源码底座（#187，Haisu 本次会话授权） | 本地干净 herdr `e35f393`、其 Cargo/VT/PTY 与原始 UI；既有 Viva 工作台及 #156 人工验收失败记录 | 自行重实现未达到用户需要的产品质量；采用原始源码基线，在该底座补 Viva 成员/任务/执行归属、live grant、脱敏与数据保全 | 直接复用，不新建第三套终端平台；先导入原样源码、保留传递许可证并构建验证。初始导入不切换默认入口、不迁移用户数据，不等于安全集成完成。现行路线见 [[ADR-0012]] / [[Roadmap]]；原零复制裁决保留在 [[Research-Herdr-Runtime-Parity]] |
| B 的 runtime domain adapter（#191，**只读开发接线已实现，完整 admission/执行未接**） | Viva Store / MemberRegistry / TaskRegistry / events，另已检查 AuthorityEngine / ChannelRegistry / LaunchSpec / redaction；Herdr 原生 headless server / JSON API / client-shell / PTY | 原先无可直接链接的库入口，Core Host 与旧 PTY 耦合；Herdr ingress 没有 Viva host-bound 来源/live grant，不能启动两个执行 owner 或仅包外部 CLI | [PR #197](https://github.com/zuohaisu/viva/pull/197) 提取原源码为库，由 Viva composition module 注入窄只读/拒绝服务，原 server 进程读 canonical facts、记录真实 host incarnation/PID；原生客户端/PTY/detach/reattach 实测。复用原实现，不造 TUI/PTY/调度器。default-off 只是隔离开发门，不是永久双底座；raw client authority、真实 spawn/exit/Execution 与跨 backend 仍未接，不据此宣称安全成员宿主或整单完成。见 [[Herdr-Viva-Integration]] §10；三项产品契约仍按 §4，不以预览拒绝旧 host 代替正常升级继承 |
| 原生 transport facts + worker-channel resolver（#197 后续，基础校验，未接 effects） | Interprocess peer_creds、Darwin LOCAL_PEERPID；Core ChannelRegistry / worker_credentials / canonical Execution / AuthorityEngine | Darwin 原库无 peer PID；有 credential/角色声明并不能证明精确 channel、执行与成员关系；同 UID 不能当 owner | 只补 OS PID gap，实际 binary 拒绝伪造 peer/User 字段；Core resolver 联查 host-issued channel、credential、Running Execution 后再查 live grant。没有新 authority 平台。PID/UID 不是 principal/当前 writer，Core 正向 fixtures 不是 Native member process；签发与 live process/descriptor 绑定及 effect 接线仍缺。见 [[Herdr-Viva-Integration]] §11 |
| native owner-frontend admission（#197，受限开发原型） | Core ChannelRegistry/CallerIdentity、UUID credential、canonical events/Execution/worker credentials、native socket peer facts 和既有 proc_bsdinfo | raw client 可绕过 JSON admission 进入 hello/input，缺少 host capability/process binding | 最小 client_authority + native embedding callback：独立随机 secret/私有文件，双端点 bind 后发布，实际 socket/lifetime 比较，audit 后安装 channel，每 raw frame 验证。不新增 daemon/PTY/schema/role/scheduler/crypto 平台；只有零 pending/live execution/active credential 的 owner-only phase，真实 member/AgentCli session/descriptor binding 仍待接；不是同 UID 沙箱或 Haisu 本人意图证明。见 [[Herdr-Viva-Integration]] §13 |
| owner capability anchor（#199 decision B，历史；Keychain 方案已由 2026-11-14 要求取代，见 §18） | §13 的 host-issued secret/private file、socket peer PID/UID、lineage refusal，以及 macOS legacy Keychain API；无新增 daemon/PTY/平台 | 0600 owner 文件对独立同 UID 进程可读；lineage 不是 OS sandbox；QA 已复现 sibling 与 setsid/double-fork worker 都能 pause host | 每个 host incarnation 一个不落盘 anchor，由生成 TUI 经继承 fd 交付；server 只接受 live host id 的 anchor；新 TUI reattach 从 login Keychain 读取，空 trusted-app list 要求用户在场；缺失/陈旧/不符固定拒绝并写 `native_owner_auth_refused`，绝不产生 `native_host_paused`；lineage 拒绝保留为 defense in depth。Keychain 每 incarnation 一项，旧项因 host id 检查而无效但不自动删除；Linux 无 user-presence provider，新进程 reattach 明确拒绝。Keychain 交互未在 CI/probe 执行，不能宣称该路径已验证；见 [[Herdr-Viva-Integration]] §17 |
| 无 Keychain 的本地 runtime 重连（#191，PR #200 未合并） | 既有 per-host anchor / inherited fd、Core ChannelRegistry / AgentCli、OS peer/lifetime、私有文件与原子 rename | 原先 Keychain 用户在场交互阻塞普通启动／新进程重连，用户已明确否决；旧 probe 注入凭据没有覆盖默认路径 | 删除 Keychain provider/FFI/开关，透明加载精确 host incarnation 的 0700/0600 runtime capability；使用 AgentCli 与 local_runtime_controller 来源，不声称人类在场或同 UID OS 沙箱。显式成员绑定和 live grant 校验保留；真实默认冷启动／control／detach／新进程 reattach 与旧会话接续已验证；CI、项目独立 QA、合并及用户安装仍 pending。见 [[Herdr-Viva-Integration]] §18 |
| backend-neutral launch preparation（#197，Core 复用接点，Native effect 待接） | 既有 server::dispatch 内的 AuthorityEngine / MemberRegistry / TaskRegistry / launch intent / attribution/location 检查 | Native 若为复用 canonical 准备而启动旧 Host，会带入第二个 PTY owner；复制准备逻辑又会形成两套语义 | 原检查移到 TaskRegistry::prepare_member_dispatch，既有真实 dispatch 改用同一方法；新方法不鉴别 caller、不 spawn、不当授权 lease；ingress/pause/effect 仍须调用方负责。3 无 Host fixtures、11 真 dispatch 和完整 default/native suite 已验证；见 [[Herdr-Viva-Integration]] §12。不是新调度/authority/PTY 平台 |
| prepared handoff glue（#196，owner 2026-11-08 已合并为 `76d81cf`，main CI success） | 原 Viva `Host` / Unix listener / SCM_RIGHTS / terminal registry / schema registry / exit watcher；历史 v1 sender | 原接收方 receipt ACK 早于绑定/收养；历史 sender 在 ACK 后删除常规 socket，不能让接收方随后才尝试获取唯一 owner 所需资源 | 复用原 Host，READY 前预绑定并实测 Ping，停驻所有 reader/watcher，schema 不迁移、不 crash-reconcile；同一宿主的端点 alias 可失败而不丢 session，v2 以 prepared capability 防不兼容旧 receiver。不是新 daemon/TUI。复现、边界与未验项见 [[Herdr-Viva-Integration]] §9 |
| native execution lifecycle（#198，open） | canonical prepare/confirm/LaunchSpec/record_result、herdr argv workspace/PTY/exit、owner capability | 只读桥与 canonical 准备之间没有真实进程/退出接点；不能靠 pane/屏幕推断 | 唯一 native effect API `viva.execution.start`：host-bound owner + canonical grant/task/member 检查后才创建 pane root argv；记录真实 PID/start marker/LaunchSpec/exit；关闭路径先在删状态前记未知退出（tab.close 先确认/成功后再报），replay 带 intent_state，handoff 不结算；spawn/confirm 失败 unresolved 但保留 owned 防 gate 污染。第三轮独立 QA 无阻塞通过；O2 冗余幂等上报、C1 positive-path seam 为后续观察。不是 member ingress/脱敏/stop/pause/跨底座；见 [[Herdr-Viva-Integration]] §14 |
| native member ingress（#199，open） | host-issued MemberExecution channel/worker credential、check_bound_worker_action、canonical event、Redactor、真实 pane 进程 | 成员进程没有任何身份与 ingress；owner gate 见到 active credential 就拒绝 | prepare 时签发凭证并仅经 env 交付；报告要求真实 peer 为确认进程或 descendant、start marker 匹配、live grant 含 member_report；成功写 canonical event（detail 已 redact），拒绝固定 marker，退出撤销。不是成员发起 dispatch/终端控制/脱敏/跨底座；见 [[Herdr-Viva-Integration]] §15 |
| legacy live inheritance + native default entry（#199，open，head `1257b37`） | 旧 Viva handoff protocol 2 的 sender/receiver/`acknowledge_prepared`、`Client::connect`/`ServerRestart`、SceneBook、Herdr `App::new_from_handoff` + `ImportedHandoffRuntime` | native host 没有 handoff receiver，也没有 SceneBook/manifest → Herdr SessionSnapshot 的映射；裸 `viva` 要么拒绝，要么启动空 native session | 先读 SceneBook，再接收 manifest + 每 terminal 一个 PTY master fd，**不提前 ACK**；映射为 `ws-legacy-N`/tab/pane，保留 child PID、rows/cols、ANSI 与名称，孤儿 pane 保留；全部接管且两端 server_ready 后才 ACK，旧 host 退出。失败只 drop fd、旧 host 继续服务；stale socket 仅在全部拒绝连接时忽略。明确是降级导入，cwd/split/focus/cell size/agent/worktree 丢失；Unix-only。见 [[Herdr-Viva-Integration]] §16 |
| native public-entry / domain CLI adapter（#191 P1，PR #202 待 QA／合并） | Herdr 原 renderer、JSON API、detached-daemon、App request queue；Viva Navigation、canonical execution preparation/stop、Store 和 durable events feed | workbench/open 仍进入旧 UI，顶层领域命令被 blanket legacy gate 拒绝；新 CLI 若直接启动旧 Host 会形成第二个 PTY owner | 仅补命令映射、additive viva.workspace 方法和窄 DomainServices callback；三入口统一 native，store-only query 不建 Host，autostart 复用原 daemon/session 设置，raw shutdown 也在 App 串行队列先结算 owned bindings；未集成 effects 明确拒绝。没有新 TUI、registry、PTY、daemon 或授权平台。non-native 历史检查链与数据/协议库仍保留，不是 native 产物的 fallback；实际证据与限制见 [[Herdr-Viva-Integration]] §19 / PR #202，P2–P5 见 #191 固定进度评论 |
| native member effect / persistence adapters（#191 P2 第一段，PR #208，开发候选） | Core check_bound_worker_action / prepare_member_dispatch / delegate non-expansion、Herdr App queue/PTY/spawn/confirm/replay、Redactor/ByteRedactor、原 session atomic writer / rotating trace writer | 成员 dispatch/handoff 无已授权 native 接点；原 session/trace 不过 Viva secret policy，短 secret 前缀还会遮挡长 credential 的完整匹配 | 仅新增两种 process-bound effects；server 安装不可反序列化 peer/lifetime，效果前复核 source/target 整条 live chain（最多 64），不借 controller。handoff 保留成员 claim 来源、进入 brief 而不完成 Task；指定 sink 新写入前脱敏，真实 PTY 与原始资产不变，history 仍禁用。没有新 authority/调度/PTY/store 平台；其余 P2 effects 与全出口未完成。证据及 pending 见 [[Herdr-Viva-Integration]] §24；不是已合并/实装/人工验收 |
| native cooperative upgrade / installer glue（#201，PR #206，部分交付；新 head 待 QA） | Herdr fd handoff/prepared/commit/rollback、App 串行队列与 endpoint supervisor；Viva capability/OS birth identity、exact-schema Store；实际 HTTPS installer；File descriptor + libproc/dyld mapped-vnode / Linux proc-self executable | native gate 拒交接、本地前端 shutdown 即退出、installer 只换文件；QA 另确认 stale/no-op 分类缺口及首次 pathname hash 的真实 TOCTOU | 复用旧链路补重连、安装事务和非零失败；QA 修复以连接事实判无 runtime、files-current 仍重试 activation、无前端诚实输出，并对同一打开 descriptor 校验内核执行 image 的 device/inode 后 hash，不仅前移缓存或信任可复制 UUID。C fixture 验 SDK ABI；不加 daemon/PTY/调度/认证平台。仅兼容 protocol-1 shell；0.3.10 活 host、member transfer、npm/稳定包完整回退仍未完成。实际证据与所有边界见 [[Herdr-Viva-Integration]] §21 / §23 / #201；不是整单或 M1 完成 |
| `executions/` | 旧 `run_manager`/`agent_sessions`（ticket-run 绑定）、`subprocess` | 需要"一次执行固定记录成员/任务/模型/工具/位置/授权，可并发、可停止、可恢复" | 新组件（薄）：Popen + 进程组 + append 记录；不引入调度框架 |
| 旧 Web 控制器 |（HTTP 面）、`gh`/MCP（外部工具） | 协调成员需要**真实可调用**的 dispatch/status/result/stop 接口，且不能伪装成用户请求 | 新组件：CLI + grant 校验；不写自定义 RPC/server |
| `tasks/` | 旧 ticket contract / run state | Task 是意图对象，须跨执行存活并与 Worktree 解耦 | 新组件（薄）：一任务一 JSON 文件 |
| `permissions/grants` | 旧 `delivery_policy`（owner 授权） | 委派需要"来源 + 范围 + 委派关系 + 不可放大"的记录 | 新组件：append-only grant ledger；owner 授权部分**直接复用** |
| `projects/` | Workspace 注册表 | Workspace ≠ Project ≠ Repository（ADR 0009） | 新组件（薄）：项目注册 + 仓库绑定 |
| `knowledge/` | 旧 run events / 旧文档的 experience≠memory 纪律 | 四类知识的归属边界 + "复用证据"的可判定定义 | 新组件：append-only entries + usage；不引入记忆框架 |
| `github/` | `gh` CLI（已安装且已认证）、旧 GitHub 连接器 | 只需只读关联与证据读取，且必须禁止写操作 | 新组件（薄）：白名单式只读 `gh` 调用 |
| TUI 并发 | 旧 `_worker_running` 全局布尔 | 同一个成员要能并行多个执行，停止互不影响 | 用执行注册表取代布尔；归属取自执行记录（bug 修复） |
| Rust `update/` | GitHub Release artifacts + SHA-256 (`release.yml`), npm wrapper/platform optional dependencies, system curl, tar/flate2/semver/tempfile | No user-invoked upgrade entry; replacing an npm-managed binary would desynchronize package versions | Thin `viva update [--check]`: npm upgrades its own global prefix; standalone macOS uses bounded HTTPS downloads, checksum/version verification and atomic binary replacement; no state migration, implicit server restart or member maintenance |
| `workflows/`（F01） | Task/Execution/grant（V03/V04）、`gh`/git（V08）、task brief、退役流水线的失败经验 | 交付型任务需要可配置的步骤/角色/证据/重试预算，且不能再造固定 ticket pipeline | 新组件（薄）：工作流是数据（步骤×角色×证据×预算×转移）；推进只认绑定真实 head 的证据；保护动作注册期拒绝；无 ticket/run/verdict 对象 |
| `maintenance/`（F02） | knowledge lifecycle/skills（V11）、git 只读检查（V08）、TaskRegistry | 运行期复审只有手动管理；需要带证据、幂等、可逆、授权门控的提议机制 | 新组件：session 窗口 + dedup 提议 ledger；本模块无删除/prune/远端写；worktree 与整洁类仅人审 |
| `tools/computer/`（F03） | `orca computer` CLI（本机已装已授权）、`osascript`、members 探测 | 成员需要经 Viva 定位→动作→核验地操作浏览器/原生应用，带授权与前后证据 | 新组件（薄）：复用现有工具的 argv 适配 + 审计 + task 级授权 + 跨进程前台 lease；不写自动化平台 |
| `memory/`（F04） | 用户实际运行的 Hermes bundled Holographic（`~/.hermes/hermes-agent`，v0.21.4+canary，`fact_store` 工具接口）、knowledge 的 external_ref 机制 | bundled schema 无成员/项目作用域、无来源、无可恢复退出（`remove_fact` 是物理 DELETE） | 新组件（薄）：Python 适配器复用真实 provider；Viva 层补 per-member link + 来源 + usage + archive/restore；不重写 FTS/HRR |

### 6.1 首个独立 Rust 版本的执行体验缺口（2026-09-28，规划）

以下为新规划，不改变 §5–§9 的 Python 现状记录。产品投入使用要求见 [first-usable-version.md](First-Usable-Version)。

| 新模块/组合 | 已检查能力 | 真实缺口 | 交付原则 |
| --- | --- | --- | --- |
| 交互终端 | 当前 runner stdin=DEVNULL；Orca 的公开实现；成熟 PTY/终端库 | 日常 Agent TUI、输入/resize/scrollback 与有界进程生命周期 | V05 核对源码/库及许可证后选择；不因开源就搬 Electron |
| 多 worktree 开发工作台 | 仓库 worktree service/discovery；Git/gh；V02/V03/V05–V09；Orca 行为与源码 | 用户无法只开一个 Viva 即管理多个任务、终端、改动和恢复 | V14 组合现有事实与小接口；不新建工作流状态源，不依赖 Orca.app/外部 CLI 通过验收；Viva 打包拥有的源码 helper 需验证退出与预算 |

候选复用的固定源码与耦合证据见 [Orca reuse audit](Research-Orca-Reuse-Audit)，实现与运行均待验收。

## 7. 历史持久状态：2026-09-27 Python `~/.viva/`

```text
~/.viva/
  config/       settings.json · workers.json（执行工具）· roles.json · engines.json
  residents/    <member-id>.json           成员记录（identity + role + engine + tools）
  workspaces/   registry.json              Workspace 注册表
  projects/     registry.json              Project 与 repositories
  tasks/        <task-id>.json             任务、产出、未完成事项
  executions/   <execution-id>.json        执行记录（归属/授权/状态）
                logs/<execution-id>.log    原始 worker 输出（0o600，结束时脱敏）
  authority/    grants.jsonl               grant / revocation / refusal 证据
  knowledge/    entries.jsonl · skills/    四类知识 + 技能（SKILL.md）
  experiences/  journal.jsonl              append-only experience
  worktrees/    <repository>/<task-id>/    按任务隔离的可写工作位置
  runtime/      state.json                 当前成员/workspace/会话
```

要求：原子写、0o600/0o700、`schema_version`、secret 先脱敏再落盘、全部可重载、`VIVA_HOME` 可覆盖（测试用）。历史 `~/.ticket-autopilot/` 不被读写。

## 8. 权限与授权（本轮的完整规则）

权限词汇仍是 READ / PROPOSE / ACT_WITH_APPROVAL / ACT_AUTONOMOUSLY / FORBIDDEN（`src/viva/permissions/`），但规则从"一切必须用户发起"扩展为：

1. 用户发起的动作 → ACT_WITH_APPROVAL；
2. 成员发起的派发/停止 → 必须持有效 grant（ADR 0007），否则 FORBIDDEN 并记录拒绝原因；
3. 无 grant 的自主调用 → FORBIDDEN（`invoke_worker_autonomously`）；
4. 远端/受保护动作（push 保护分支、merge、approve PR、自授权）→ 只有 owner 能授权，成员永不获得；
5. 请求来源不被改写：`request.kind` 只能是 `user` 或 `worker`，两者不能互相冒充。

## 9. 诚实约束（反人设表演）

- 成员记录是**配置 + 历史 + 知识**，不是"已证明的完整 Self 连续性"。CLI/TUI 明确这么说，测试锁定这组字段。
- Experience journal 永不被称为 Memory。`personal_memory` / `self_model_candidate` 是**人工策展**的条目，带 provenance；没有用途记录的条目不叫"已复用"，`self_model_candidate` 没有任何自动晋升。
- 没有反思调度、没有自动 Self-Model 演化、没有 Jev 集成：文档与 UI 都写"未实现"。
- 成员名不是代码：`Viva ≠ Samuel` 仍然成立，测试断言核心不出现成员名分支。

## 10. 迁移安全承诺（本轮遵守情况）

- 未删除运行数据（`~/.ticket-autopilot/`、`qa-verdict.json`、`tasks/` 归档）。
- 未删除他人工作：worktree 生命周期仍是人工授权（AGENTS.md），本轮只创建/使用 Viva 自有的 `~/.viva/worktrees/`。
- 被保留能力的验证随代码一起搬走并继续运行。

## 11. 明确不在本轮范围

自动反思循环、Self-Model 演化、Jev 决策辅助集成、daemon、远端写操作（push/PR/merge 自动化）、多用户/云、Orca 作为执行 driver 的集成评估、任何旧子系统的复活。每一项都需要单独、有证据的里程碑。

## 12. Rust 宿主裁决（2026-09-28 历史基线，非当前实现状态）

2026-09-27，Haisu 批准 Rust 技术方向。唯一权威结论为 [ADR 0011](ADR-0011)，其中记录实施默认组合 Tokio / Ratatui / Crossterm、已有能力与缺口、所有权、退出与恢复、资源/速度/构建验证。后续批准 Pi 作为首个默认对话宿主，以交互终端与小型扩展接入；身份与长期资产独立于 harness，RPC/SDK 仅为未来可选路径。2026-09-28，用户另批准 SQLite + 普通文件保存 Viva 状态，与外部记忆分开。在该历史基线时，Rust、PTY、Pi 扩展与 SQLite 状态层均尚未实施（后续已交付，见 [[V13-Python-Retirement]] 与 [[Roadmap]]）；Holographic 的公开 Hermes 实现已通过[专项研究](Research-Hermes-Holographic-Memory)定位；用户实际版本与 Pi/其他 harness 接入尚未验收，研究不构成后端接入批准。

§5–§9 是当时 Python 实现及历史改造记录，不是 Rust 已落地的证明；当前 Rust 交付状态见 [[Roadmap]]。此次文档裁决没有替换 `src/viva/`、数据格式、安装入口或 CI；后续实施可直接替换 Python；旧源码、内部结构与接口没有延续或兼容义务，验收以有效产品需求、用户数据保全及授权边界为准，具体规则只见 ADR 0011 §4。之前的多轮技术研究进入 [历史存档](Technology-Selection-Archive)，其中阶段性推荐不再作为现行决策。

## 2026-10-06 工作台导航与终端现场补充

这是对 §6 复用表与当前工作台组合路径的**补充**，不改写早期迁移证据。#11/#14/#44/#46 已提供注册、PTY、pane 树与状态来源；[#74](https://github.com/zuohaisu/viva/issues/74)–[#77](https://github.com/zuohaisu/viva/issues/77) 补文件组合入口、每 worktree tabs/layout、agent-only 状态定位，以及终端样式/输入/几何投影。先复用 vt100/成熟 adapter，只有阻断性缺口被证据确认才替换；不重建常驻 server。这是 2026-10-06 的复用与缺口记录；#74–#77 现已由 PR #106 / #111 / #125 / #126 交付关闭。当前实现状态见 [[Workbench-Navigation]] §5；旧人工验收失败与后续 #156 收口见 [[Roadmap]]，不再把本段作为尚待实施的排程。

> 状态维护（2026-10-18，[#186](https://github.com/zuohaisu/viva/issues/186)）：依据实时 issue / PR / 合并与既有验收记录修正过期状态；本轮未运行产品测试或真实验收，历史证据不升级为当前 PASS。


## 2026-11-17 CI 检查频率修订（#204）

Haisu 已批准 alpha 前阶段精简日常 CI，以更短反馈时间支持当前 M1 开发。复用现有 GitHub Actions workflow／Git diff／测试和真实 PTY probe，仅用事件条件区分 PR/main 日常检查与手动完整检查；没有新增调度平台或删除测试。完整 imported／native lint 与历史迁移矩阵转为手动，核心执行归属／授权／生命周期仍日常运行，文档 diff 不启动产品测试。实施尚待 PR CI／QA／owner merge，5–8 分钟为目标、非已验证结果。策略、调查样本与未验边界见 [[Herdr-Viva-Integration]] §20 / [#204](https://github.com/zuohaisu/viva/issues/204)。本修订不改变 M1 里程碑，不重写既有验收记录。
