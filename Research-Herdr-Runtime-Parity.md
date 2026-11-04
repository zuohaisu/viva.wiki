> **Provenance** — Migrated 2026-10-06 from `docs/research/herdr-runtime-parity-2026-10-01.md` @ zuohaisu/viva@871a00a · 迁移自主仓库该文件；正文相对链接已改为 Wiki 链接，原始状态/日期/作者行保留，原文以 Git 历史为准。

# Herdr 架构与功能映射研究：Viva 终端运行时的对齐、冲突与裁决点

> **路线裁决已被取代，历史正文保留。** Haisu 在本次会话明确授权“直接照搬 herdr 的代码，然后基于 herdr 的代码进一步开发”，并提供本地 checkout；来源与实施记录见 [#187](https://github.com/zuohaisu/viva/issues/187)。因此下文 §5–§7 的路线 A／零复制不再约束当前实施，§4 对路线 C 成本的判断只是当时研究估计，不是对直接复用源码的禁令。现行边界见 [[ADR-0012]]，当前阶段见 [[Roadmap]]。新基线固定为本地干净提交 `e35f3937b0efe40ec0dab675709c68e1d8e8c9e6`（Cargo 版本仍为 0.9.3）；不是下文审计的 `347f9c9`，也未假定最新上游更适合。当前构建、测试与人工验收必须看 #187 的实测证据，不能沿用旧 PASS 或将授权当作实现完成。

Status: planning evidence; official docs/API/source metadata inspected, no herdr source line-by-line audit, nothing built or benchmarked. Route decision: **A 原生实现**（2026-10-01，Haisu 裁决，见 §5/§6）；同日三轮逐项裁定收齐（§5.1–§5.3），ADR 0011 §6 修订以 [ADR 0012](ADR-0012) 草案提出（同 PR）. Date: 2026-10-01.

[Goal check] This work advances Viva's runtime capability by mapping herdr's full feature surface onto Viva's user stories and naming the exact ADR conflicts and decision points a "herdr-like Viva" requires.

## 1. 定位、固定来源与许可

用户的问题是：能否让 `viva` 启动后"像 herdr 一样"——在 TUI 里展示 worktree 和工作中的 agent，且不需要插件、现有 herdr 能实现的都要实现。本文回答三个前置问题：herdr 到底有什么；每一项映射到 Viva 的什么现状与缺口；哪些项目与已接受裁决冲突、必须先裁决。它是 [Orca 复用审计](Research-Orca-Reuse-Audit) 的同族后续：同一"多 worktree 并行 agent 工作面"目标，herdr 是其中终端复用器形态的成熟参照物。

审计对象是开源项目 herdr（"the runtime your coding agents live on"），v0.9.3。来源固定如下，本文全部引用以该状态为准：

- 仓库 [herdrdev/herdr](https://github.com/herdrdev/herdr)，master HEAD `347f9c99bc95672e5ebcb26753648e85801d3c71`（2026-09-30）。官方 [agent guide](https://herdr.dev/agent-guide.md) 引用的 [ogulcancelik/herdr](https://github.com/ogulcancelik/herdr) 经 GitHub API 实时核实是该仓库转移前的旧地址，现重定向到 `herdrdev/herdr`。
- 许可 **Apache-2.0**（API 实时读取）。允许复用与修改；若复制其代码或实质性材料，须保留其许可与版权声明，Viva 的许可不代替这些声明。约 41.6k stars。
- 规模（GitHub API 实测）：第一方 `src/` 为 **376 个 .rs 文件、约 9.75 MB**（粗算 25–30 万行）；另有 vendored 的 Ghostty VT 解析 crate（`crates/ghostty-vt`）与打了补丁的 `vendor/portable-pty`。作为对照，Viva 现有 `crates/viva/src` 为 36 个文件、约 816 KB。
- 技术栈（Cargo.toml 实读）：ratatui 0.30 + crossterm 0.29 + tokio + portable-pty + 自带 VT 仿真 + interprocess 本地 socket + clap。与 [ADR 0011](ADR-0011) 记录的实施默认组合同栈。

## 2. Herdr 功能全景（以官方文档为准）

概念模型：**session（后台 server 上的命名空间）→ workspace（项目容器）→ tab（布局单元）→ pane（真实终端）**。客户端可随时 detach/attach；进程活在 server 里，不活在客户端里。

| 功能域 | 具体能力 |
| --- | --- |
| 复用器核心 | 后台 server + 命名 session；workspace/tab/pane 树；鼠标优先（点选、拖边、右键菜单）；tmux 兼容 prefix（ctrl+b）；navigate/copy/resize 模式；pane zoom |
| Agent 感知 | 识别约 20+ 种 agent CLI（Claude Code、Codex、Copilot、Cursor、Gemini、opencode、Crush、Qwen 等）。状态 working/blocked/done/idle/unknown；sidebar 按 pane→tab→workspace 汇总。检测三层：前台进程树识别 → 屏幕清单（对底部缓冲快照跑 TOML 规则，最后手段）→ **per-agent lifecycle hook 集成（权威状态）**。官方文档明说屏幕检测会误报，hook 集成才是可靠来源 |
| Agent 操作 | `agent explain/wait/prompt`（发送并等待）、`pane attach` 直连、自定义标签与 metadata token、远程 manifest 更新；`agent wait` 是 server 持有的事件，客户端退出后仍存活 |
| 会话状态 | detach/reattach 进程不停；server 重启后恢复布局形状 + 可选 pane 历史回放 + 经集成恢复 agent 原生会话（记录 resume 命令）；live handoff（更新/远程连接时转移活 PTY，实验特性）；无头固定尺寸终端供编排 |
| Worktree | `worktree.create/open/remove`：在配置目录批量建 worktree、以分组 workspace 呈现在 sidebar 的 Git 区、移除先安全后强制；worktree 动作挂在 Git workspace 行上 |
| Socket API | NDJSON over Unix socket/Windows 命名管道；`herdr api call` 与交互 REPL；方法组覆盖 server/notification/client/session/workspace/worktree/tab/pane/popup/layout/agent/events.subscribe/integrations/plugins；`session.snapshot` 提供全量引导快照；带协议版本 |
| 插件 | manifest 化的可执行工作流插件（动作、事件钩子、自定义 pane、链接处理）+ GitHub 分发。**用户已明确 Viva 不需要** |
| 多机 | `--remote` 瘦客户端；本机与保存的 SSH 机器同窗、agent 列表合并、各自独立重连；SSH 保活与 control socket 复用 |
| 配置面 | 键位、主题（内置 + 自定义 TOML + 明暗自动切换）、UI（sidebar 行/宽度、pane 边框、tab 栏、状态区、窗口标题）、toast 通知与音效（按 agent 配 mp3）、scrollback、终端默认（shell/login/cwd 策略）、实验项（pane 历史、kitty 图形协议、CJK 输入法光标跟随）、环境变量族（HERDR_SESSION/SOCKET/ENV/THEME…）、日志轮转 |
| 其他 | onboarding、自更新（更新时 live handoff）、嵌套启动阻断（HERDR_ENV）、给 agent 用的 SKILL.md、Windows 支持含 WSL 说明 |

## 3. 逐项映射到 Viva

| Herdr 能力 | Viva 现状 | 缺口量级 | 与既定裁决的关系 |
| --- | --- | --- | --- |
| 后台 server + detach/attach | 无。`viva` 是单进程宿主 | 大 | **与 [ADR 0011 §6](ADR-0011) 直接冲突**：已裁决"关闭 TUI 后暂停派发与维护，不提供独立于界面的常驻 daemon"。要 detach 必须先修订该 ADR，这是用户裁决项 |
| workspace/tab/pane 布局引擎（鼠标、prefix、zoom） | [tui/](https://github.com/zuohaisu/viva/blob/main/crates/viva/src/tui/mod.rs) 有导航外壳 + 单焦点 pane 投影；无布局树/鼠标/模式机 | 中 | 无冲突；ratatui 能力范围内的新增 |
| 终端仿真 + 有界 scrollback | [terminal/](https://github.com/zuohaisu/viva/blob/main/crates/viva/src/terminal/mod.rs) 已有 vt100 解析 + 2000 行上限 + 全保真脱敏磁盘日志（V05, issue #14） | 小（可选换/对齐 herdr 的 ghostty-vt） | 无冲突；ADR 0011 §5.3 已预留"具体库待实现验证" |
| PTY 生命周期与进程组回收 | [terminal/session.rs](https://github.com/zuohaisu/viva/blob/main/crates/viva/src/terminal/session.rs) 已有 SIGTERM→升级 SIGKILL→确认 reap 的全流程 | 基本对齐 | 无冲突 |
| Agent CLI 识别与五态展示 | 无 | 大（20+ CLI 的规则/钩子是持续维护的产品面） | **方向同构**：herdr 自己也发现屏幕检测不可靠、改用集成钩子拿权威状态——这正是 ADR 0011 §5.2"终端输出只是原始记录，不能靠 ANSI 猜权威结论"的 Viva 版本。Viva 可做"屏幕推断仅作展示、权威状态走受控接口"的双层 |
| Worktree 展示与 create/open/remove | [git/](https://github.com/zuohaisu/viva/tree/main/crates/viva/src/git) worktree service + TUI 导航已有 | 小到中（缺"worktree 分组 workspace"式 UI 汇总） | 无冲突；注意 charter 的 worktree 生命周期人工管控规则不因 UI 好用而放宽 |
| Socket API + 事件订阅 + agent wait/prompt | 无独立 socket 面（有 Viva CLI） | 大 | ADR 0011 §5.4 把 RPC/SDK 留作"未来可选"；若做，是新增裁决而非既有路线 |
| 插件/市场 | 无 | — | 用户已排除，无需动作 |
| SSH 多机同窗 | 无 | 大 | 本地优先之外的能力，ADR 无此项；属范围裁剪裁决 |
| 主题/音效/通知/kitty 图片/CJK IME 实验项 | 无 | 长尾 | 非北极星必需；进入与否属范围裁剪 |
| 自更新/安装器 | npm 分发已有（PR #39） | 小 | 对齐自身路线即可，不需要照搬 |
| 无头固定尺寸终端供编排 | terminal spec 已可固定 cols/rows | 小 | 无冲突 |

结论：**"启动后像 herdr"的体验骨架（多 pane + worktree 行 + agent 状态）对 Viva 是"补强既有种子"，而"全部功能对等"里有三块（常驻 daemon、socket 编排面、20+ agent 检测矩阵）每一块都接近或超过 Viva 现有整个宿主的体量，且第一块与已接受 ADR 相反。**

## 4. 三条路线与代价

延续 [Orca 审计 §5](Research-Orca-Reuse-Audit) 的裁决框架，按宪章 Architecture Order（先复用、后最小 glue、再建新组件）：

- **路线 A：原生长大（ADR 0011 现行路线）**。不动 daemon 裁决，把 terminal/tui 长成多 pane 网格 + worktree 分组展示 + agent 状态双层（屏幕推断仅展示、受控接口为权威）。估计为"数月量级的持续切片"，不是数年；每个切片可独立验收。
- **路线 B：包一层 herdr**。Viva 做控制面（成员/任务/授权/记录不变），经 herdr 的 CLI/socket API 把它当作被监督的终端运行时；最短路径获得完整 herdr 体验。代价：必须修订 ADR 0011 §6 的无常驻 daemon 裁决（herdr server 常驻是其前提）；引入第三方二进制运行时依赖（版本固定、Apache-2.0 notice、升级受 herdr 节奏约束）；且经 ANSI 屏幕拿到的 agent 状态仍不能当 Viva 的权威证据。
- **路线 C：fork/vendor herdr 源码**。Apache-2.0 允许；能力最全。代价：从此维护约 30 万行外部快速迭代代码，与宪章"不为保留而保留、按缺口最小实现"相反，长期成本三路线最高。

本文不替用户选路线；第 5 节列出必须由 Haisu 裁决的问题（2026-10-01 已裁决，见 §5）。

## 5. Haisu 的裁决（2026-10-01 记录）

2026-10-01，Haisu 对 §4 的路线选择裁决：**路线 A——原生实现，读 herdr 学思路，自己实现**。该裁决同时给出其余各问的答案，均为路线 A 定义的直接推论；若后续推翻应在此追加记录，不回写历史：

1. **ADR 0011 §6 不修订**：无常驻 daemon 的裁决保持。herdr 的 detach/attach 与跨重启活恢复不在路线 A 范围内；"像 herdr"限定为前台运行期间的多 pane 体验，加上 §6 语义的重启恢复（恢复事实与归属，恢复动作显式触发）。
2. **范围锚定**："都要实现"锚定到 §3 表中与 Viva 北极星相关的功能域：多 pane 布局、worktree 分组展示、agent 状态展示层、无头固定尺寸终端。SSH 多机、插件、主题音效、图片渲染、自更新通道按长尾排除，不进切片。
3. **路线**：A（本条即裁决本身）。
4. **agent 状态定位**：屏幕推断仅作展示层；验收、派发与恢复继续走受控接口（ADR 0011 §5.2），写进对应切片的验收记录。
5. **第三方二进制依赖政策**：随路线 B 出局，不适用。

### 5.1 二轮裁定（2026-10-01，逐项过审）

同日 Haisu 逐项复审功能面，**路线 A（原生实现）不变**，但第一轮第 1、2 条中被本轮裁定取代的子项按"追加不回写"规则记录如下：

已裁定：

1. **常驻 server + client/server 拆分：要**（detach/attach 的前提）。→ ADR 0011 §6 需修订，修订文本待本轮全部裁定收齐后随本文档一并提出；§6 切片序列同步重排，server/client 拆分将成为新的早期切片。
2. **detach/attach：要。**
3. **live handoff（活 PTY 转移）：要**（依赖常驻 server）。
4. **SSH 多机同窗：后续阶段必须，首版不做**（建立在常驻 server 之上）。
5. **音效与 toast 通知：要。**
6. **主题系统：首版不做，后续加。UI 国际化：首版不做，后续加。**
7. **agent 检测首版范围：codex、claude、codebuddy、qodercli、cline、hermes、pi coding agent，共 7 个**；其余按"需要哪个加哪个"。注：herdr 现有规则表可见 claude/codex/cline，codebuddy/qodercli/hermes 大概率需自建规则（自建同时避免 §7 的实质性材料复制问题）；pi 在 Viva 内可经受控扩展取得权威状态，优先于屏幕推断。
8. **不要：插件与市场、onboarding 向导、面向 agent 的 SKILL.md。键位自定义：暂不需要。**

待裁定（已请求解释，解释后由 Haisu 裁定）：

- 跨重启"活恢复"（进程未死过的类型二恢复）与 live handoff 的工程边界
- 屏幕推断的定位（权威状态 vs 仅展示层）
- kitty 图片协议渲染
- socket API 终端原语编排面
- CJK 输入法光标跟随
- 常驻 server 回归后，关闭 TUI 时任务派发与定期维护"继续还是暂停"（§6 原文为暂停，daemon 语义下两者皆可行）

### 5.2 二轮裁定补充（同日，§5.1 待裁定的处理）

1. **类型二活恢复：要**。fd 级活转移进范围；边界照旧——仅覆盖 server 重启/升级场景，关机断电仍走类型一（恢复事实 + 显式恢复动作 + 原生 resume）。
2. **kitty 图片协议渲染：首版不做**。图片展示需求由后续桌面客户端承载，TUI 版届时再评估。
3. **socket API 终端原语编排面：要**。定位为"agent 编排 agent"的基础设施（sendKeys / wait / prompt / 事件订阅）。约束：socket 调用必须经 Viva 授权校验（grant 语义延伸到 socket 层），不得成为绕过授权的旁路；ADR 0011 §5.4 的"RPC 未来可选"指 Pi 内部 RPC，与本 API 是两回事，修订时一并写明。
4. **CJK 输入法光标跟随：暂不跟进**（herdr 亦仅列为实验特性，尚不成熟）。首版接受"能打、候选框可能不跟手"；实际使用暴露问题或生态成熟再立项。
5. **关闭 TUI 后任务派发与定期维护：继续**，且**必须提供显式暂停操作**。细则随 ADR 0011 §6 修订草案定义：运行/暂停两种 server 状态；暂停=不接新派发、不跑维护周期，已运行执行不受暂停误停（停单个执行用既有 stop 语义）；CLI 与 TUI 双入口；可选"关窗即暂停"策略配置（默认继续）。

### 5.3 三轮裁定（同日）：屏幕推断定位

Haisu 裁定：**屏幕推断不作默认权威**。理由：Viva 生态中的自模型容器必须经受控通道取得 agent 内容（在 claude 等工具里跑了什么、形成了哪些总结、做了什么任务），交容器判定是否保存——权威事实只有受控申报一条来源；屏幕推断降为展示辅助。此裁定确认 ADR 0011 §5.2 不变；受控申报通道同时承担自模型容器的取材职责（容器侧策展规则属自模型边界，Viva 保证通道与留痕；raw event 不自动成为 memory）。

至此二轮全部待裁定项收齐。ADR 0011 §6 修订与终端原语 API 定位以 [ADR 0012](ADR-0012) 草案提出；§6 切片序列同步重排。

## 6. 路线 A 的执行含义与切片序列（2026-10-01 按二轮/三轮裁定重排）

路线 A 的证据基线不变：herdr 的价值是"哪些能力组合成立"的活样本，不是代码来源。Viva 带走思路——session→workspace→tab→pane 导航树、检测分层的谨慎、按功能域拆配置——全部不经其代码独立实现；实现落在 Viva 既有领域模型（成员/任务/执行/授权）之上，不照搬 herdr 的 pane 中心模型。

范围变化声明：本节初版（无常驻 server 的子集）给出的"1–2 万行"量级估算已因二轮裁定（常驻 server、类型二活恢复、编排 API）**不再适用**；扩围后的规模不在此编造数字，以各切片验收记录累积实测。

切片序列（建议作为 [V14 issue #27](https://github.com/zuohaisu/viva/issues/27) 的子问题拆分，与已关闭的 V05/V06/V07/V08 能力衔接；顺序按依赖排布）：

1. **常驻 server + client/server 拆分**（`terminal/` + 新 `server/`）：server 持有 PTY、仿真状态、有界日志与 socket 面；TUI 降为客户端；detach/attach 第一版；V05 进程组纪律整体迁移；无头固定尺寸终端顺带落地（TerminalSpec 已支持固定尺寸）。验收：关客户端 agent 不死；重连恢复视图；socket 骨架上未授权调用被拒且留审计。
2. **多 pane 布局引擎 + worktree 分组工作台**（`tui/` + `git/`）：客户端内 pane 树（分割/焦点/zoom）、多快照同屏绘制预算；V08 worktree 服务分组呈现，行上挂 create/open（remove 仍人工授权）。验收：≥3 终端 + 1 shell 同屏，切换/resize 邻居互不影响；真实仓库 ≥3 worktree 可进入。
3. **类型二活恢复 + live handoff**（`server/`）：fd 级转移覆盖 server 重启/升级；转移失败路径退回类型一。验收：server 升级式重启期间 agent 输出流不中断、scrollback 保留。
4. **agent 状态三层 + 自模型容器取材通道**（`harness/` + `tui/`）：pi 经扩展受控申报（权威）；7 CLI（codex、claude、codebuddy、qodercli、cline、hermes、pi）进程树识别 + 屏幕辅助展示（UI 标注 unverified）；claude 等钩子集成起步；受控通道向自模型容器提供 agent 内容，由容器判定保存。验收：7 CLI 状态展示；pi 权威状态与屏幕辅助并列呈现、不互相冒充。
5. **终端原语编排 API 全量**（`server/` + `authority/`）：sendKeys/wait/prompt/events.subscribe + 会话/pane 管理；全部调用过 grant 校验、留审计。验收：orchestrator 全流程（创建 pane→派 prompt→wait→收结果）零越权、全程留痕。
6. **暂停/恢复与关闭策略 + 类型一恢复闭环**：pause/resume 双入口、close-policy 配置（默认 continue）；SQLite 恢复事实与归属、显式恢复动作、原生 resume（Pi resume 属 V09/V10 交界，不在此片承诺）。验收：关 TUI 派发继续；pause 不派发且不停在跑执行；重启不丢归属、不重跑完成任务。
7. **范围内排后 / 后续阶段 / 不做**：音效与 toast 通知、主题系统、UI 国际化（范围内，随核心切片后排）；SSH 多机（后续阶段必须）；kitty 图片协议随桌面客户端评估；不做——插件与市场、onboarding、SKILL.md、键位自定义、CJK IME 专项。

每一片走标准 worktree→PR 流程；V12 的 16 路并发资源门槛扩展覆盖常驻 server 稳态内存与恢复路径；多 pane 不等于 16 个常驻渲染，绘制仍走 V06 的"缓存快照、单渲染者"纪律。

## 7. 许可与归属合规

> **#187 导入后的文件级核查补充（初步，不是合规放行）**：本地固定基线 `e35f393` 中，`vendor/libghostty-vt/src/shell-integration/bash/ghostty.bash` 和 `zsh/ghostty-integration` 的原始头声明确是 GPL-3.0-or-later（部分源自 Kitty），不能被 herdr Apache-2.0 / Ghostty MIT 概括覆盖。PR #188 初次导入保留了这些头，但漏附完整 GPL 文本，后续提交补齐于根 `licenses/GPL-3.0-or-later.txt` 并在 THIRD_PARTY_NOTICES 逐项标明。源码公开本身也是再分发，不能只在二进制发布前处理。完整 tracked source、图片/音效/赞助方标识授权、Cargo/Zig 传递依赖与实际产物组合仍待核查；当前不建议合并/集成/发布，也不能断言整个 Viva 必须 GPL 或全部已经合规。具体证据、修正提交及待办见 [核查记录](https://github.com/zuohaisu/viva/issues/187#issuecomment-6463821458)。下文保留历史零复制时期的规则与来源，不代表当前导入已经通过许可证审核。

**2026-10-28，#190 后续实测（补充，不是合规放行）**：在 `21b0fa1` 的未修改 tree `98b3f4e` 上，机械扫描覆盖全部 2,945 个 tracked blobs（包含 dotfiles）；官方 Cargo metadata 记录 297 个全平台包，另保留 22 个 Zig manifests 与 8 个顶层素材的 hash。它不是最终产物 SBOM，也不证明逐项授权。新增发现：`zsh/.zshenv` 是第三个 GPL-3.0-or-later 脚本；`pkg/libintl/libintl.h` 明示 LGPL-2.1-or-later；Chromium 来源键码表需要 BSD 声明；simdutf 还含独立 BSD 片段，manifest 5.2.8 与内嵌版本 9.0.0 不一致，精确来源未解决。补齐 LGPL 与 Chromium 许可文本不等于清除其余问题。两个 MP3 在 `src/sound.rs` 中通过 `include_bytes!` 嵌入，禁用播放不能规避分发义务；8 个素材的来源/授权仍未解决。

同轮在 Intel macOS 13.7.8 使用固定 Rust 1.96.1 / Zig 0.16.0 重试构建：Zig 下载 uucode 返回 HTTP 400；原 URL 经 curl 下载后由 Zig 校验为 manifest 指定的相同 content hash 并写入缓存，构建继续暴露 translate-c 的 `HttpConnectionClosing` 与其他固定资源 HTTP 400。未改依赖或原始源码；仍无真实 binary、上游 Rust suite 或 TUI PASS。根 suite 初跑失败保留；降低并发并仅为该进程设置 Git 初始分支 master 后为 610 passed / 1 ignored。上游 Python maintenance 暴露本机缺 sha256sum 和 Git 2.39.2 不支持 `diff --default-prefix`，不能沿用旧机器的 156 PASS。具体命令、日志、局部通过/失败及后续证据以 [#190](https://github.com/zuohaisu/viva/issues/190) 为准。人工 UI、独立 QA、素材处置、法律范围判断和真实包义务均 pending；当前不进入 #191 的默认入口替换或发布。

**2026-10-28，PR #192 独立 QA 后的修正（原 head `ed7abd5`）**：QA 指出原盘点虽然读取全部 blobs，但仅输出命中文本和顶层 `assets/`，因此遗漏了树内 Fira Code 字体等二进制素材；该缺口属实，原记录不能理解为全部文件均有路径/hash 留证。字体 `pkg/freetype/res/FiraCode-Regular.ttf` 的 name 表明示 Copyright 2014–2021 The Fira Code Project Authors、版本 6.002、OFL 1.1；后续交付补入 Fira Code 上游 6.2 的完整 OFL/版权文本与本字体的版权行。`pkg/libpng/pnglibconf.h` 指向树内缺失的 png.h 许可，补入上游 v1.6.38 的完整 LICENSE；本地头与 release prebuilt 仍有版本及版权年份两行差异，精确来源不作已解决声明。schema 2 改为每个 blob 保留路径、SHA-256、kind、Git mode，覆盖原树 2,945 个文件（48 binary / 1 symlink / 2,896 text），并给真实 Git 遍历补测试、接入现有 CI。kind 是字节分类启发式，不是授权裁定。raw logs 保留原本地路径并明确披露，原 fmt 空输出的人工记录另以带命令/时间/退出码的真实重跑补证；`viva_commit` 随 HEAD 改变，跨提交复现以 `source_tree` 和数据字段比较。修复结果与新 head 的 QA/CI 以 [PR #192](https://github.com/zuohaisu/viva/pull/192) / [#190](https://github.com/zuohaisu/viva/issues/190) 为准，不将本 dev 自查升级为独立 QA 通过，原构建与人工 UI / 法律范围仍 pending。

**2026-10-28，#190 原始运行基线后续（取代“仍无 binary / 构建被下载阻塞”的当前状态，不改历史记录）**：在 Viva `48ce171` 上保留原始 tree `98b3f4ed…`，以固定 Rust 1.96.1 / Zig 0.16.0 成功构建 Intel macOS 13.7.8 binary，真实 `--version` / `--help` 成功。独立 bare object store fetch 到原始 `e35f393` 后 tree 完全相等，核对覆盖字节、mode、symlink。Codeberg Git 明确返回 IP 封禁，未规避封禁；另一个公开 GitHub 仓库具有同一 translate-c 提交，Zig 内容 hash 与原 pin 精确一致，固定 aro 和 Ghostty 归档也逐一校验缓存，未改源码/URL/hash/版本。拒用了 hash 不符的 bundled translate-c 候选。

同轮 nextest：**3,714 passed / 12 skipped**（12 个手动 profile 未执行，单列名称）；maintenance/architecture：156 passed；真实临时 Git 2.51.0、uutils sha256sum 0.2.2 修复旧机器工具缺口，未用假工具。`just check` 默认并发有 SSH fixture 超时，记录保留；隔离 HOME/XDG、降低并发后 Unix lint/tests/maintenance/integration 完成，最终缺 Windows SDK 配置而退出，未接受或下载 SDK，故整条不能写 PASS；docs 单独通过。根 suite 为 610 passed / 1 ignored。全新临时 HOME、配置、UDS 的原始 TUI 通过真实 PTY 的输入/Unicode、横竖分屏、鼠标焦点与滚动、resize、detach/attach，后者确认 shell PID 和 terminal IDs 不变；保存 raw ANSI（无损 gzip）、事件、API 对照和 pyte 文本投影。仅操作/停止任务自建 named session，client exit 0；不是物理截图或人工视觉验收，不是 Viva grant 已接通。

许可补充：恢复并索引 24 份 native/workspace notices（包括 uucode 被 Zig `.paths` 过滤的 Unicode/width 许可，逐文件 Git blob 核对），记录当前 target 155 个 normal/build Cargo packages 与 notice hash；simdutf h/cpp 精确匹配 Ghostty `e89cc0b`，h 也匹配固定 base `44f2a44df`，但不等于官方 v9 release amalgamation。8 个顶层素材的固定源 path history 仅补 provenance，不证明授权。objc2 固定上游 LICENSE.md 本身提示 Apple SDK derived-work 分发范围不明确，保留原文交合格专业人士，不由 agent 放行。剩余素材/嵌入数据、themes notice、实际最终包及语言 runtime/compiler-rt notices、Windows、独立 QA 与人工 UI 仍未收口；#190 不关闭，#191 前置不自动解除。命令、失败重跑、hash、原始 UI 对照交付于 [PR #193](https://github.com/zuohaisu/viva/pull/193)（`6a98584`；尚待当前 head 的独立 QA/owner 合并），详见 [#190](https://github.com/zuohaisu/viva/issues/190) 与该分支 `research/herdr-190/completion/`；当前路线与 M1 不变。

**2026-10-29，合并状态与 #190 许可材料后续（补充，不是整单／发布放行）**：Haisu 在本次会话确认 #193 QA 完成且由 owner 合并；GitHub 实际 merge 为 `dce71a2cffba0bd2975ac5a97a1ec04a0c3d6ee3`，对应 [main CI success](https://github.com/zuohaisu/viva/actions/runs/40902317392)。上文当轮的“待合并／不建议合并”保留为历史状态，不否认 owner 的后续合并，也不把该动作解释为未知授权或 #191 放行。没有据此新增独立 suite 复跑或物理 UI 验收记录。

新 [PR #194](https://github.com/zuohaisu/viva/pull/194) 在原 worktree 从已合并 main 继续，未改原始 tree、版本或依赖：

- 从官方离线锁定 Cargo metadata 和既有 hash 清单导出 155 个 target 包的 111 个去重完整 notice 文本，实际 CLI 重复输出逐字节一致；不是 SPDX 自动选择、最终 linked SBOM 或 objc2 许可解释替代品。
- X11 RGB 数据全部 782 个有序颜色／名称 token 行与固定 Xorg mirror 相等，原字节存在空白差异；补完整 Open Group／Oracle 版权／许可。fontconfig 的 1,585 个 casefold 项与 Unicode 17 的有符号 16-bit 生成表示吻合，补原数据版权和当前 Unicode V3 全文，不声称精确历史 generator 或已运行 fontconfig 行为测试。
- 607 个缓存主题逐文件 Git blob 对应固定 iTerm2 collection `752a9c079396cc9939b86e893578ed81e80c140f`；恢复 collection MIT／CREDITS，但其条款明确保留各主题作者自己的版权／许可，不能泛称全包 MIT。没有把主题 payload 加入仓库；未来实际携带须逐项确认或明确排除。
- Foot 来源 keymap 及 Spleen／Terminus 预期像素数据补原版权和 MIT／BSD／OFL 文本；独立公开 mirror 不等于证明精确改写版本，也未绕过 Codeberg 封禁。另保留 Rust 1.96.1 标准库版权／依赖声明与 Zig 0.16.0 及 bundled runtime 声明，明确它们是多平台保守候选，不据此推断全部实际链接或整产品许可。
- **五个 Nerd glyph 的来源已进一步明确**：原例子说明 JetBrainsMono Nerd Font，且数据对应固定 NF 3.4.0 font blob `235a07aef9028e2953076efc9038f1b1182f8b2b`。实际 fontTools 逐项比较坐标／endpoints／on-curve flags 和规范化 glyph 字节全部相同，没有缩放、几何归一或去 hint。原 Symbols-only 及 Ghostty base 的旧字体候选不吻合，未偷偷替换。完整 JetBrains／Nerd Fonts／Powerline／Font Awesome／Devicon 声明保留，字体数据按具体 MIT／OFL 条款，不按包外壳统一 MIT/Apache；Font Awesome font 条款与 SVG/JS 条款区分。没有许可或复制例子程序逻辑，没有重新生成原 golden PNG，也不据此授予商标或整产品合规保证。

审计 suite 本地由合并基线 13 项扩展至 21 项通过；真实 Cargo／fontTools 检查另有独立命令记录，CI 的数据完整性检查不是重新下载实测 font 的证明。源／产物义务及未决事项分别列于 `research/herdr-190/license-closure/obligations.json` 与 `THIRD_PARTY_NOTICES.md`：八个顶层素材、四个 Kitty 二进制 fixture、Kitty 选定 Unicode-6 diacritics 范围、主题具体作者权利与 Apple SDK 范围仍明确有边界；B 必须在实际包内携带适用全文并核查实际组合，不能只附链接或 JSON 即宣称完成。新 head 独立 QA／人工 UI 仍另记，#190 不关闭，M1 路线与 #191 前置不变。证据、后续 commit／CI 以 #190 / #194 为准。

**2026-10-31，A 关闭与 B 接口提案（取代此前“#190 不关闭／B 前置未解除”的当前状态，保留历史证据）**：#194 已合并为 `fc5b414`；#195 已合并为 `9935ebbd5f0b20fbf2d9e82bb798106929f94261`，[main CI success](https://github.com/zuohaisu/viva/actions/runs/41150877718)；#190 已由 owner 关闭。`research/herdr-190/closeout/` 补固定 Unicode-6 数据与 297 项重建、八素材和四 fixture 的属性检查、补充全文 notices 和风险登记。属性不证明作者身份或授权。Haisu 已选择对保持原样的媒体与 objc2 依据上游发布者声明处置记录中的风险；这是 owner 的风险决定，不是 agent 或专业人士的法律结论，也不再要求素材替换来重新打开 A。原始源码、版本和 binary 未变；人工视觉仍 `HUMAN_VISUAL_REVIEW_PENDING`，不能由 owner 关闭 A 推断 PASS。

下一步进入 #191，具体提案见 [[Herdr-Viva-Integration]]，包括真实代码接点、单一 runtime owner、来源绑定/live grant、旧宿主拒绝自动切换、命令冲突、最终包通告与实际安装验收。**Proposed，不是实现或验收完成**；其公开命令与切换契约待 Haisu 批准。当前没有切默认入口、迁移数据、接管用户会话或发版；A 的原始证据不能冒充 B 的 integrated binary 证据。

路线 A 的合规基线是零复制：读 herdr 学思路、自己实现，不触发 Apache-2.0 的任何声明义务（permissive 许可也不要求 clean-room 流程）。红线沿用 [Orca 审计已立规则](Research-Orca-Reuse-Audit)：实际复制代码及实质性材料时须保留其版权与许可声明，另行保留第三方许可，Viva 的 MIT 不代替这些声明。

- 若未来任何切片出现逐字/近似逐字复制（代码、注释、测试用例、规则表结构）：该 PR 必须同时引入 `THIRD_PARTY_NOTICES.md`（组件、版本/commit、许可证、来源链接）并在 README 加致谢节。herdr 无 NOTICE 文件（2026-10-01 核实），NOTICE 随附义务为空。
- 若引用其检测规则表（`distribution/agent-detection/*.toml`）的实质内容，视为实质性材料复制，按上一条处理；自建规则表配自测样例不触发。
- `@zuohaisu/viva` npm 分发若将来捆绑任何第三方二进制，发行包内须随附对应许可文本。
- 不以 "herdr" 名称或商标为 Viva 背书（Apache-2.0 §6）；本文档这类事实性来源说明不受限。

## 8. 已验证与未验证

已验证：herdr 官方站点与 docs 的功能面（2026-10-01 实时抓取：agent guide、agents、session-state、configuration、socket-api）；GitHub API 元数据（Apache-2.0、约 41.6k stars、Rust 主导、HEAD `347f9c9` 固定）；`src/` 与 vendored 规模实测；Cargo.toml 依赖栈实读；Viva 侧 terminal/tui/git 模块现状（源码头注释实读）与 ADR 0011 全文。

未验证：herdr 源码逐行审计（本文止于官方文档 + Cargo.toml + API 元数据层，未读其 pane/检测/恢复的具体实现，也未本地运行 herdr）；官方文档与二进制实际行为的逐项对照；路线 A/B/C 的成本估算为研究级判断，非实测数据；§6 切片序列为建议，未经 issue 拆分、排期或任何实现；herdr 检测矩阵对具体 agent 版本的实际准确率；其 vendored ghostty-vt 与 Viva 现用 vt100 crate 的行为差异。研究工件不构成实现、验收 PASS 或性能证据。
