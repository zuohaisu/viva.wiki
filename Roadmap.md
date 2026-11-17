# Roadmap

Status: **Accepted**（Haisu 2026-10-14 在 [viva#100](https://github.com/zuohaisu/viva/issues/100) 裁决接受，按 milestone 推进）· 基线：2026-10-06，`origin/main` @ 871a00a
> **Provenance** — 由 [PR #64](https://github.com/zuohaisu/viva/pull/64) 的 evidence-driven roadmap 提案与主仓库发布/issue 记录综合而成；Wiki Roadmap 为 canonical 位置。PR #64 已于 2026-10-06 关闭、未合并（提案内容迁入本页），全文仅作背景。阶段编号不对应 npm minor 版本；现行宪章与 accepted ADR 继续约束实施。

## 当前核对入口（2026-11-16 UTC，#203）

以下是当前实现／渠道／验收状态，取代下文历史段落中的“open／未合并／未部署”现状用语；原 head、失败和当时 pending 证据保留，不反推 QA 或人工 PASS。**M1 和 M1 → M3 → M2 → M4 顺序不变。**

- **实现基线 `dc7b974`** 已包含 PR #199（`b6d50a14`）、#200（`e6754e0`，无 Keychain）及 #202（`dc7b974`，统一 native 入口／领域命令）。native bare/workbench/open 共用 Herdr；legacy Host 只留 non-native 开发／历史检查与数据读取，不是 native fallback。默认 Cargo features 尚不启用 native，源码构建必须显式 `--features herdr-runtime`。
- **公开稳定渠道**：GitHub Release/tag 与 npm 三包 latest 仍 `0.3.9`（tag `ab7feac`），不包含嵌入 Herdr 或 #200/#202。**内网 `0.3.10`** 是 `e6754e0` 加 owner 指定版本元数据覆盖，双架构真实安装与默认 PTY 证据见 [[Herdr-Viva-Integration]] §18.3，不包含 #202；不把这次安装证据转给新候选。
- **行政状态与验收分开**：#191 已由 owner 于 2026-11-15 关闭，#187 仍 open。本页历史“#191 保持开放”不是当前 GitHub 状态；关闭不自动证明原单全部验收通过。P0/P1 已有实现，P2（成员 effects／脱敏）、P4（最终 tar/npm 许可组合）、P5（同一最终候选实装／人工 UI）未由本次文档工作完成；保留原门槛与来源，余项归属由 owner 收口，不擅自重开旧单。
- **P2 开发候选（2026-11-17 UTC）**：[PR #208](https://github.com/zuohaisu/viva/pull/208) 交付第一段 process-bound member dispatch/handoff 和指定 session/trace/LaunchSpec argv/report/brief 新写入脱敏，不经 controller；固定基线真实 RED、18 次成员负向请求、626 default / 46 native / 27 module / 3727 imported / 40 Pi 与 PTY 证据及原失败均保留。**尚未合并，当前 head CI / 独立 QA / owner merge / main CI 待结果**；1 ignored / 12 skipped、真实 Pi/model/ARM 最终候选/实装/用户数据/人工 UI 均未升级为 PASS。P2 prompt/wait/terminal-control 和全出口仍未完成，P4/P5 与 M1 退出门不变；#191 closed 是行政事实，不自动重开，固定进度评论保持 P2 in progress。代码／证据／复用缺口见 [[Herdr-Viva-Integration]] §24、[[Transition-Record]] §6。#201/#206 升级代码没有混入本候选。
- **升级仍是缺口**：[#201](https://github.com/zuohaisu/viva/issues/201) 跟踪完整安装→运行态切换→客户端恢复及失败回退。旧→native 有降级 live PTY 导入；native→native 自动激活／重启恢复尚未完成，不能用文件替换、`--version` 或重连当作升级成功，也不能通过文档删掉已批准要求。
- **CI 后续**：#205 已合并为 `52f23cc`，未改产品执行代码；本次 worktree 已快进该 main。`dc7b974` 的完整旧配置 [main CI](https://github.com/zuohaisu/viva/actions/runs/43930970392) 与 `52f23cc` 的日常 [main CI](https://github.com/zuohaisu/viva/actions/runs/43937044115) 均 success，但检查范围不同：当前 Markdown-only PR 仅 diff check，imported 全量／历史迁移等留手动完整入口，不把 omitted 当 PASS。#201 的实现 PR #206 仍 open，不提前将其能力写进 main。
- **文档收口**：[#203](https://github.com/zuohaisu/viva/issues/203) 修构建／安装／命令／更新矩阵、原生安全覆盖与历史架构说明，不改变产品行为、不发版、不操作用户会话。当前代码映射见 [[Transition-Record]] §5.1，集成快照见 [[Herdr-Viva-Integration]] §22，渠道见 [[Releases]]，升级见 [[CLI-Update-Validation]]。

## 路线目标

North Star 以 [[Core-Thesis]] 为准（本页不另写一版）。路线层面的目标是：

> Haisu 从任何受支持的工作入口找到同一批长期成员；成员能换模型、换工具、换会话继续任务，在授权范围内组织其他成员，并把有来源的工作经验用于后续工作。

衡量路线的四个问题：

1. **能工作吗？** 不依赖 Orca，从普通终端完成真实并行任务。
2. **能接着工作吗？** 会话结束或模型更换后，目标、决定、未完成项和必要知识不蒸发。
3. **能组织工作吗？** 一个协调成员受控分派、跟进、交接、核验证据，而非仅向几个窗口输入文字。
4. **积累能保全吗？** 成员资产可导出、恢复，最终可跨设备使用，不绑定供应商或某一进程。

herdr 现在是工作台直接复用的源码底座（Haisu 本次会话授权，见 [#187](https://github.com/zuohaisu/viva/issues/187) / [[ADR-0012]] 的路线修订），不再只作为自行重实现的参照；Orca 仍是工作台体验参照。二者不是 Viva 的终局。记忆不是全量日志，自模型不是人格提示词，编排不是固定 Dev→QA 流水线（[[Core-Thesis]]、[[ADR-0008]]）——[[User-Stories]] Story 7 的 Dev → QA → 打回修复流转仍是目标（Haisu 2026-10-14），由协调成员按任务与 grant 动态派发来实现，而不是在代码里写死顺序（见 M3）。

## Current Stage

**M1 — 日常主力终端工作台（可用性收口）**。基础已超过"准备从零做第一期"：成员/任务/执行/授权/恢复的 Rust 领域实现、herdr 形态常驻运行时（V14 S1–S6）、V15 工作台深化已合入并随 v0.3.0 发布，后续 UI / herdr 交互修复也已有交付。当前不做新平台，收口**可用性与真实使用验收**。Haisu 2026-10-14：先完成 M1，然后 M3，再 M2，然后 M4（[[Goal-Drift-Log]]）。M2 的范围和退出门等 Resident 容器讨论收口后再按 [[ADR-0013]] 改写，本次不改。

**Current Milestone（状态修正 2026-10-18）**：仍为 M1 可用性收口，不因版本已发布而宣布退出。旧 [[First-Usable-Version]] / [#27](https://github.com/zuohaisu/viva/issues/27) 人工验收已按失败结束；成功打开 `.code-workspace` 的证据保留，后续 herdr 交互替换与工作台人工验收转入 [#156](https://github.com/zuohaisu/viva/issues/156)。0.3.8、0.3.9 均已发布但未通过 Haisu 人工验收（[#156 最新结论](https://github.com/zuohaisu/viva/issues/156#issuecomment-6228120765)）。[#21](https://github.com/zuohaisu/viva/issues/21) 的 Intel / 16 真实 Agent / 故障负载项继续保留，旧三路 Codex 部分记录不能替代它们。

**当前实施路线修订（[#187](https://github.com/zuohaisu/viva/issues/187)）**：Haisu 因既有自行复现 herdr 的产品质量不满足要求，明确授权直接以 herdr 源码继续开发，并提供本地 checkout。M1 目标与 M1 → M3 → M2 → M4 顺序不变；M1 当前首要动作改为：固定本地 `e35f393` 原始源码基线 → 构建、测试与真实 UI 对照 → 在该底座补 Viva 必需差异 → 通过归属/授权/脱敏/数据保全与人工验收后替换默认入口。停止把既有 TUI 的逐项模仿作为主要收口路线。初始源码导入不是集成完成，不复用旧工作台的绿色 CI 或人工验收结论；Resident、Task、Execution 不等于 pane/CLI 屏幕状态。已有用户资产保持不动。原始 herdr 的 socket 不具备 Viva live grant，未补齐前不得作为 Viva 成员自主执行入口。长期记录见 [[Research-Herdr-Runtime-Parity]] 的 supersession 说明和 [[Transition-Record]]。

**Research / implementation boundary**：Rust 原生记忆存储已通过 [#109](https://github.com/zuohaisu/viva/issues/109)、PR #132 / #135 交付；不再把 Hermes / OpenViking 选择写成当前实现前置。后端比较与是否自动启用仍是研究问题，见 [[Open-Questions]]。Resident 容器是同一产品的成员连续性能力，部分实现已交付，见 [[Resident-Container]] 的状态表；self-model 自动演化与完整调度 daemon 仍未交付。

## Completed

| 里程碑 | 交付 | 证据 |
| --- | --- | --- |
| Rust 首版实现（V01–V13） | 成员/任务/执行/授权/恢复/知识/GitHub 只读、SQLite 状态层、Pi 扩展、安装发行；Python 运行时退役 | Rust 基础已交付；#18 / #19 / #21 的真实验收仍开放；[[Rust-Rollout-Plan]] · [[V13-Python-Retirement]] |
| 后续能力（F01–F04） | 交付工作流、知识复审维护、计算机操作、历史 Holographic 接入（现行记忆已改为 Rust 原生） | issues #23–#26（closed）；[[F01-F04-Acceptance]]（含待独立复验项） |
| herdr 对齐运行时（V14 S1–S6） | 常驻 server、detach/attach、多 pane、类型二活恢复、agent 状态三层、编排 API、暂停语义 | PR #50（2026-10-01）；[[Research-Herdr-Runtime-Parity]] · [[ADR-0012]] |
| 工作台深化（V15 系列） | 文件浏览器/diff、PR 状态与合并后清理、agent 交接、自动同步、限额定时恢复 | PR #59（2026-10-03）；发布 [v0.3.0](https://github.com/zuohaisu/viva/releases/tag/v0.3.0) · [[V15-Workbench-Deepening]] |
| 工作台 UI | herdr 风格 workbench chrome（19 角色 Catppuccin 配色、sidebar spaces/agents/tasks、状态栏版本徽章） | PR #61（2026-10-06） |
| 发布线修补 | PTY 控制终端 fd 修复（#70）、`viva update` 经 S3 live handoff 自动重启 server（#71）、项目级独立 QA 提示（#69）；GitHub Wiki 成为 canonical 文档（#68） | PR #67/#68/#69/#70/#71（2026-10-06）；发布 [v0.3.2](https://github.com/zuohaisu/viva/releases/tag/v0.3.2) / [v0.3.3](https://github.com/zuohaisu/viva/releases/tag/v0.3.3) |
| 安装与更新 | npm 分发 `@zuohaisu/viva`；`viva update` 原子升级 | PR #39 · PR #52；[[CLI-Update-Validation]] · [[Releases]] |

## Current（2026-10-18 状态核对）

- **发布与验收分开**：最新 tag / npm latest 是 0.3.9（[[Releases]]）；该版本人工验收未通过。main 后续合入的改动不自动包含在发布包内。
- **启动缺陷**：[#133](https://github.com/zuohaisu/viva/issues/133)、[#134](https://github.com/zuohaisu/viva/issues/134) 仍开放，报告基线为 0.3.7 / `252a543`；先在当前 main 复现，适合同一个 agent 处理共享的启动 / socket 路径。这里没有宣称已派发或已复现当前版本。
- **已修复，不重复派发**：#63 / #77（PR #126）、#66 / #101（PR #103）、#86（PR #93）已交付关闭；#74–#76 同样已关闭。旧文把 #103 标作 open、把四个工作台切片标作未实施的说法作废。
- **已合并，仍有验收收口**：#174 / #175（绘制）、#176 / #177（弹层 / 滚动条）、#178 / #179（键鼠 / 选词）、#180 / #181（手动 npm 工作流）、#182 / #185（PR 状态与整份 PR 文件）均已合入 main。各合并提交 CI success 只证明 CI；最终 head 的 QA、真实 PTY / 工作台、真实手动发布等未验项以各 issue 为准，不重复实现。#185 于 2026-10-18 合并；核对时没有开放 PR，这不证明没有本地工作。
- **真实环境安装**：#172 的 README 已随 PR #173 合并，独立 QA 对 `95f36c0` 无阻塞；Tailscale + 真实二进制安装仍待已授权环境验收。
- **历史 V15**：#53–#58 已按原单全部勾选的验收记录、Haisu 合并 PR #59 与合并后 CI 归档关闭；没有为归档增加当前版本重验要求。旧单键不是当前键位。#55 的 merged 清理入口已存在；#185 没有留下“再实现清理那一半”的任务。见 [[V15-Workbench-Deepening]]。
- **仍开放的验收 / 决策**：#18 真实 Pi、#19 分叉 / 跨 harness 交接、#21 平台与负载、#156 当前人工验收；#112 仍需 owner 决定配置文件形态。未验与待决定不能作为整套功能未实现的依据。

## 2026-10-06 已批准的 M1 工作台收口

Haisu 2026-10-06 明确批准 [[Workbench-Navigation]] 的交互与实施方案：workspace 顶部切换/组合，左上 project/worktree、左下 agent sessions 状态，右侧 terminal tabs/panes；每 worktree 独立现场，点击 agent 回到已有 pane。这一**具体收口方案已批准**；本页整体（含 M2–M4）于 2026-10-14 一并接受。

- [x] [#74](https://github.com/zuohaisu/viva/issues/74) Workspace 打开/组合与 `.code-workspace` 兼容。
- [x] [#75](https://github.com/zuohaisu/viva/issues/75) 每 worktree tabs/分屏/现场恢复。
- [x] [#76](https://github.com/zuohaisu/viva/issues/76) Agent-only 状态总览与跨现场导航。
- [x] [#77](https://github.com/zuohaisu/viva/issues/77) 原生 agent CLI 的样式/光标/输入/resize/滚动/鼠标。

四项已由 PR #106 / #111 / #125 / #126 交付并关闭；不再执行原来的并行开工计划。#63 / #66 的修复也已完成。#18 / #19 / #21 保留各自真实验收，#27 的旧人工验收失败与后续 #156 收口见上文；切片交付不代表整体人工验收通过。

## Next（M1 可用性与证据收口）

**优先执行 #187 的源码底座替换路径**：保留原样行为和许可证，先建立可构建、可比较的真实二进制；后续直接在其上补 Viva 的领域与安全能力，不再先翻译成另一套 TUI。构建、上游测试、真实双客户端与人工 UI 体验各自留证据；未执行保持 pending。默认入口切换、旧代码退役及数据转换需要有具体检查结果，不能靠源码复制宣称完成。

**#187 当前交付拆分（Haisu 已批准）**：[#190](https://github.com/zuohaisu/viva/issues/190) 为 A（原始运行基线与许可核查）；[#191](https://github.com/zuohaisu/viva/issues/191) 为 B（必要 Viva 集成、默认入口、数据保全、安装/更新与真实安装人工验收），B 依赖 A。2026-10-28 A 初轮受固定 Zig 下载阻塞，后续通过原 pin 内容 hash 校验的独立归档/cache 恢复后，**原始 Intel macOS binary、CLI、3,714 项 Rust 测试和隔离真实 PTY TUI 烟测已有通过证据**（12 ignored profiles 未执行，非人工 UI 验收；未改原源码/依赖）。新增 native/workspace notices、155 个 target Cargo 包清单与原始 UI 对照交付于 [PR #193](https://github.com/zuohaisu/viva/pull/193)。2026-10-29 Haisu 在会话中确认该 PR QA 完成并已合并，实际 merge 为 `dce71a2`，对应 [main CI success](https://github.com/zuohaisu/viva/actions/runs/40902317392)；这不推断未提供的独立复跑范围或人工视觉 PASS。后续 [PR #194](https://github.com/zuohaisu/viva/pull/194)（待新 head 独立 QA/owner 合并）补入 155 包／111 个去重全文 notice、X11/Unicode/字体/Foot 声明、607-theme 固定来源和语言运行时声明，并以实际 fontTools 验证五个嵌入 glyph 对应 NF 3.4.0 固定字体，保留其具体 MIT/OFL 版权而非笼统按 MIT 处理。本地审计 21 项通过，不代替真实字体检查、上游 suite 或人工体验；原始 tree/版本/依赖未改。默认并发失败和 Windows SDK 缺口仍保留。八个顶层素材、剩余 Kitty 数据范围、objc2 的 Apple SDK 法律范围、B 实际最终包义务及人工体验仍未收口；新 PR 也需要它自己的当前 head QA。A 不因切片合并或这些运行证据就全部完成。见 [[Research-Herdr-Runtime-Parity]] §7 和 #190；当前不切入口、不迁移数据、不发布，M1 阶段不变。

**2026-10-31 后续，取代上段截至 10-29 的当前状态（不改写历史）**：#194 已合并为 `fc5b414`；#195 已合并为 `9935ebbd5f0b20fbf2d9e82bb798106929f94261`，[对应 main CI](https://github.com/zuohaisu/viva/actions/runs/41150877718) success；#190 已由 owner 关闭。#195 补 Unicode-6 重建、媒体属性及声明材料；Haisu 选择对未修改媒体与 objc2 依据上游发布者声明处置风险，不再将替换素材或取得专业法律意见作为 agent 自行增加的 A 重开条件。这不是法律结论或人工视觉 PASS；`HUMAN_VISUAL_REVIEW_PENDING` 保留。当前下一步是 **#191**；本轮已读实际 CLI/server/API/authority/store 与安装链，并提出 [[Herdr-Viva-Integration]] 的最小接口、命令冲突、旧活会话 fail-closed 切换和验证方案，状态 **Proposed，待 Haisu 批准公开契约**。尚未开始 B 实现、切默认入口、迁移数据、操作用户会话或发布；M1 阶段和验收门不变。

**同日升级契约修订（Haisu 明确指令，#191）**：Haisu 否决“旧活 server 阻止自动切换、由用户先手动处理”的提案，要求安装并启动新版时尽力继承旧 session，并自动关闭旧版。#191 必须覆盖旧 Viva→新 Herdr 的兼容交接，优先活转移，必要时尽力原生 resume/事实恢复并如实披露中断；确认接管后退役旧宿主，失败保护唯一活会话、保留回滚，不重复执行任务、不伪报无缝。该要求已确认，实现与验收未完成；其余契约未因此自动批准。见 [[ADR-0012]] 的升级补充及 [[Herdr-Viva-Integration]] §4B；上段旧宿主拒绝切换提案仅为被取代的历史。

**三项裁决收口（Haisu 本会话确认）**：Haisu 明确表示“那么3个裁决都确定了”。[[Herdr-Viva-Integration]] §4 的命令分组、按修订自动接续旧 session 后关闭旧版、未接通操作拒绝且不绕旧工作台均已 Accepted，不再等待同一规格批准。第三项仅拒绝未接好授权的具体操作，不是阻止整个新版启动或阻止 session 接续。#191 下一步为原 worktree 正式实施及实际兼容/安全验证；尚无实现或新验收 PASS，不因批准推进 M1 退出、操作用户会话或发版。前文的部分待批准状态仅为历史。

**#191 首段实现已进入 PR**：[PR #196](https://github.com/zuohaisu/viva/pull/196)（`4a7d8fb`）补现有 Viva 的启动时版本识别与自动 live handoff，复用既有交接而不重写 TUI。固定旧 binary 的前后对照、双客户端、同 generation 重连和 executable path 被替换均有隔离实测；本地受控全 suite 为 614 passed / 1 ignored，默认并发失败及全部未验边界保留。**尚未接入 Herdr 源码底座、完成跨底座交接或切默认入口**；现有 handoff 的 ACK/adoption 安全缺口仍待补，Root/Pi CI、独立 QA 与实际安装验收不能相互替代。详见 [[Herdr-Viva-Integration]] §8。M1 不因此退出，#191/#187 不关闭。

**#196 QA 后修复（实现 `03a7b81`，当前 head `659213c`，未合并）**：独立 QA 对 `4a7d8fb` 的早 ACK 风险给出阻塞，dev 已复现并改为完整 prepared READY：先绑定并验证接收端、准备所有 reader/watcher，再允许旧宿主退出；准备失败旧会话保活，alias 发布失败由同一新宿主的预绑定端点继续服务。补旧候选拒收/发送方回滚、运行中执行归属与停止记录、member/grant restart 拒绝审计；历史绝对路径已披露，未来 probe 用 basename/hash。10 个本地交接/故障场景通过，受控 Rust 618 passed / 1 ignored，默认并发失败仍保留；`03a7b81` CI 的两个旧 pathname-gap 断言失败保留，`659213c` 改为真实 host_id 判据并保留全部终端/ANSI/旧宿主退出检查；[当前 head CI](https://github.com/zuohaisu/viva/actions/runs/42370589974) 三 job success，actual log 确认 10 场景执行。独立复审仍 pending，不将旧报告改为 PASS。详见 [[Herdr-Viva-Integration]] §9。Herdr 接入/跨 backend/实装与人工验收仍未完成，M1 不退出。

**2026-11-08 后续（取代上段当前状态，不抹历史）**：owner 已合并 #196 为 `76d81cf`，[main CI](https://github.com/zuohaisu/viva/actions/runs/42430689255) success。[PR #197](https://github.com/zuohaisu/viva/pull/197)（head `4ee6ec2`）第一次把 Herdr 直接编为可注入的源码库，接通 Viva canonical member/task 只读面与原生 host PID/incarnation/refusal 原始事实；临时 default-off 开发门的真实客户端 autospawn、PTY、detach 与保留 shell state 的 reattach 有实测。原生 feature workspace 619 passed / 1 ignored、上游 nextest 3,715 passed / 12 skipped、维护 156 passed、审计 26 passed；所有未执行项、历史失败和 debug 大 binary 启动指纹性能回归/修复均保留。不是只重复 #196 的同底座测试，也**不是**已完成成员执行/全入口授权/脱敏、跨底座接管、默认入口或安装验收。当前 `4ee6ec2` 的 [CI 42500294717](https://github.com/zuohaisu/viva/actions/runs/42500294717) 四 job success；actual native log/artifact 确认 5 项真实 binary contract、156 maintenance、3,715 native tests 与 PTY/detach/保留状态 reattach 实际执行，12 native skipped 未执行。当前 head 独立 QA 仍 pending；raw client authority 与最终包仍有明确缺口，只限隔离开发 fixture，不交安装使用。正常升级自动接续契约不变，不能把预览拒绝旧 host 当成产品结果。详见 [[Herdr-Viva-Integration]] §10。M1、#191/#187 与人工 UI 状态不变，不发版。

**2026-11-09 继续实施**：#197 新 head `b6a62ce` 增加真实 socket PID/UID 的原生拒绝证据和 Core 的 host-issued channel / credential / Running Execution / live grant 交叉校验。新 native full workspace 623 passed / 1 ignored、上游 3,716 passed / 12 skipped；4 项权限正负检查只是 canonical fixtures，不冒充原生成员 spawn。真实连接事实也不是当前 FD writer/principal/owner；进程与 channel 的实际签发/绑定、effects/退出尚未接。新 [CI 42550898728](https://github.com/zuohaisu/viva/actions/runs/42550898728) 在执行，旧 `4ee6ec2` 绿色只保留为历史；当前 head QA pending。见 [[Herdr-Viva-Integration]] §11。下一步按该缺口接真实 Native 执行，不切默认、不交安装、不关闭 #191。

**同轮 Core 接点继续（#197 当前 `2e10b50`）**：把既有 grant/principal/task/location/attribution/幂等 intent 准备移入 `TaskRegistry::prepare_member_dispatch`，真实旧 dispatch 已复用；Native 可用它而无需构造旧 Host/第二个 PTY owner。准备是 Requested intent，不是 caller authentication、授权 lease 或 native launch 成功；调用方仍须 genuine host binding/pause/effect gate。3 准备 fixtures + 11 真实 dispatch 回归、完整 default 625 passed / 1 ignored、native feature 626 passed / 1 ignored 通过；精确 head [CI 42553595051](https://github.com/zuohaisu/viva/actions/runs/42553595051) 四 job success，actual native log/artifact 已核对，不替代 QA/人验。此前 b6a62ce 的 CI 也已完成绿色，详见 [[Herdr-Viva-Integration]] §11–12。下一步仍为真正 Native channel/process binding 与 member spawn/exit，未切入口/实装，#191 未完成。

**原生 raw frontend 再接一层（#197 当前 `9ac50b3`）**：Core channel registry + 独立随机 capability + 实际 socket PID/UID/OS lifetime；raw hello/frame 前检查、canonical admission 成功后安装 binding。真实 unknown same-UID raw 拒绝、native frontend PTY/detach/保留状态 reattach 同时通过；完整 native-feature 631 passed / 1 ignored、最终完整私有 HOME nextest 3,717 passed / 12 skipped。早先 fake-SSH 超时及原始二进制对照保留，不宣称根因已确定；新 head [CI 42589386737](https://github.com/zuohaisu/viva/actions/runs/42589386737) 运行中，不继承旧 head PASS/QA。**仅 owner-only 原型**：有 pending/live execution 或 active worker credential 就拒绝，没有 Native member/AgentCli 全来源绑定；不是 Haisu 意图/当前 FD writer/同 UID 沙箱证明，启用真实成员前须替换该门。它不修订自动继承批准契约，不切默认，不退出 M1。证据/边界见 [[Herdr-Viva-Integration]] §13。

下列是路线修订前的收口清单，保留已有问题与验收责任，但不自动构成继续修补旧 TUI 的派发指令；每项在新底座上判断是否仍适用，不删除历史证据或直接关闭 issue：

1. #133 / #134 在当前 main 复现、修复并做同场景对照；单活宿主和 socket 权限边界保持。
2. 按 #156 核验当前工作台 / 双 TUI / workspace 行为，把实际失败项交给实现，避免重开已交付切片；#182 单独补真实 gh 的 PR 面板走查。
3. #172 的 Tailscale 安装、#18 / #19 的真实 harness、#21 的平台 / 负载项分别留证据；缺工具或授权时保持 pending。
4. 近期已合并 issue 按各自未验项补齐验收 / QA 记录后再决定关闭，不因 Refs 或绿色 CI 自动关闭；历史 V15 已按既有完成证据收口。
5. 连续试用、Intel Mac、16 真实 Agent 等原有证据缺口保留；本次状态清理不重新定义退出门、不启动发布或新产品线。

## Later（后续里程碑）

顺序是 **M1 → M3 → M2 → M4**（Haisu 2026-10-14：M3 在前）。

- **M3 — 有边界的 Agent 编排与协作闭环**：M3a 受控委派（复用 dispatch/grant/F01 workflow 跑小闭环）；M3b 可恢复协作（协调会话中断后从 Task/Execution 与证据继续）。目标场景是 [[User-Stories]] Story 7：任务进入开发后，协调成员跟进，Dev 完成后交 QA 验收，不通过打回 Dev 修，通过后开 PR 并处理 CI 与冲突；可同时开多个任务槽位。边界：子 grant 不得放大（[[ADR-0007]]）、预算与升级给人、重要交付仍 owner 授权，合并由 owner 负责。自动调度任务的 daemon 是 AI 开发自动化的必需能力，开机自启应可配置（Haisu 2026-10-14，[[Goal-Drift-Log]]）；二者未实现，随 M3 规划，具体排期由 Haisu 定。
- **M2 — 单机成员连续性与可用记忆**：resume packet（Task brief + 知识选择 + 原生会话引用）；Recall→使用→修正的后端受控比较；候选→策展→生命周期。退出门：同一成员三次真实执行（新 session / 换模型 / 换 harness）仍能接续；预冻结问题集上的召回/误答/隔离对比报告。
- **M4 — 可携带资产、跨设备同步与 SSH 工作面**：本地仍是主副本。云端登录和云端保存是可选的同步与备份（Haisu 2026-10-14，[[Goal-Drift-Log]]），没有云时本地能力照常工作；显式加密导出/导入保留。SSH 多机已有 PR #159 的实现，真实远端走查仍待证据；不能把它重新派成从零实现。长尾（音效/主题/国际化/kitty 图片）按 [#49](https://github.com/zuohaisu/viva/issues/49) 跟踪。
- **研究线**：self-model 仍是先定边界、再积累候选、再用真实行为检验，然后才考虑受控演化。这是研究顺序，不是里程碑顺序。没有跨情境行为证据，不先造"成长引擎"。
- **Resident 容器（2026-10-13 方向已认可，[[ADR-0013]]）**：[[Resident-Container]] §10 的 C0 投影、C1 会话回收、C2 成员回调接口、C3 对话状态与反思归入 M2；C4 成员技能集与技能同步、协调成员晨报归入 M3。归 M3 的 C4 因此排在归 M2 的 C0–C3 之前；切片归属不变。不改变 M1 当前门槛。实现跟踪在 [#113](https://github.com/zuohaisu/viva/issues/113)（完整子单见该 epic）。#115 / #116 / #121 / #139 / #140 / #141 已交付关闭，#118 已合并待 QA / 集成收口；#114 / #117 / #119 / #120 / #142 与 #143 的退出证据仍待完成。

## User Stories 对照

[[User-Stories]] 是 Haisu 的原始场景。下表把每个故事对到里程碑；"未排期"表示还没有归入任何里程碑，由 Haisu 定。

| Story | 现状 | 里程碑 |
| --- | --- | --- |
| 1 打开 Viva 先与协调成员接触 | 未实现 | M2（成员连续性）；协调成员晨报归 M3（[[Resident-Container]] C4） |
| 2 Workspace 管理 | #74 已交付；当前工作台人工验收未通过 | M1（[#74](https://github.com/zuohaisu/viva/issues/74)） |
| 3 聊天内容分叉与重命名 | `viva conversations`（fork / rename / handoff）已交付；Pi 内的分叉受 Pi 能力限制 | M1 范围内的未关闭验收票 [#19](https://github.com/zuohaisu/viva/issues/19)（V10） |
| 4 协调成员是连续的存在，有记忆 | 原生记忆、回收与策展已有交付；跨 harness 连续性仍待 #143 证据 | M2 |
| 5 任务安排与模型选择 | 成员的模型 / 工具绑定与 dispatch 已交付 | M3（协调成员替 Haisu 选派） |
| 6 worktree 与 git 管理 | worktree / git / PR 状态已交付（V03 / V08 / V15） | M1 收口；代管归 M3 |
| 7 任务进入开发后的流程 | 未实现 | M3（见上；依赖自动调度 daemon） |
| 8 经验复用与 skill 管理 | 技能版本 / 技能集 / 技能生成已有交付；权重遗忘、原则与端到端证据未完成 | M2 / M3（[[Resident-Container]] C3 / C4） |
| 9 项目大管家（定期打扫仓库） | F02 已有人工触发的复审提案（`viva maintenance review-worktrees` / `review-repo`，经 grant 执行） | **未排期**；"定期"依赖自动调度 daemon |
| 10 沙箱的使用边界 | `gh` 登录态属于运行环境、不进容器（[[ADR-0013]] Decision 8） | **未排期** |

## Open Questions

见 **[[Open-Questions]]**（原生记忆之后的研究项、Hermes 可选互通、self-model、F01–F04 待独立复验项等）。

## 历史演化

项目方向的显式变更与漂移记录在 **[[Goal-Drift-Log]]**（append-only）；被取代的技术选型研究在 **[[Technology-Selection-Archive]]**。

> 状态维护（2026-10-18，[#186](https://github.com/zuohaisu/viva/issues/186)）：依据实时 issue / PR / 合并与既有验收记录修正过期状态；本轮未运行产品测试或真实验收，历史证据不升级为当前 PASS。

**2026-11-10 原生 owner dispatch 真进程/真退出（PR #198，已合并 70e1686）**：`viva.execution.start` 仅对 host-bound owner capability 开放，复用 canonical prepare/confirm/LaunchSpec/exit；真实 pane root argv/PID/start marker，6 项 native execution 测试（含两成员/两任务、signal 未知退出、spawn 失败 gate）、F1–F5 修复与第二轮 R1 tab.close 顺序修复已落；[CI 42797344309](https://github.com/zuohaisu/viva/actions/runs/42797344309) 四 job success。 第三轮独立 QA（head `cfaed7e`）无阻塞通过；O2 冗余幂等上报、C1 positive-path seam 测试为后续观察；owner 已合并 70e1686。仍不是 member ingress，未接脱敏/stop/pause/跨底座/默认/包/实装/QA/UI；#191 状态门仍未达。详见 [[Herdr-Viva-Integration]] §14。

**2026-11-10 原生成员 ingress 首条 canonical write（PR #199，open）**：host 在 prepare 时签发 MemberExecution channel/credential，只经子进程环境交付；`viva.member.report` 要求真实 socket peer 是确认 execution 进程或其 descendant、start marker 仍匹配、grant 含 `member_report`，成功写 `native_member_reported`（credential 已 redact），拒绝写固定 marker，退出撤销凭据；owner gate 仅放行本 host 拥有的 active credential。5 项真实 binary 测试；full native workspace 41 targets / 390 lib passed。仍不是成员发起 dispatch、AgentCli prompt/wait、terminal control、脱敏、stop/pause、跨底座、默认、包、实装或 QA/UI；#191 保持开放。详见 [[Herdr-Viva-Integration]] §15。

**2026-11-11 原生默认入口、跨底座 live 继承与 owner 控制（PR #199，open，head `1257b37`）**：feature 构建下裸 `viva` 进入原生默认入口，旧工作台保留为 `viva workbench`；启动时从应答的旧 `viva server` 接收 protocol-2 manifest 与 PTY master fd，按持久化 SceneBook 构建导入计划并由 Herdr `App::new_from_handoff` 接管，**全部 pane 接管且两端 server_ready 后才 ACK**，旧 host 随后退出。3 项真实进程继承/拒绝/stale-socket 测试并已加入 CI native job，必跑套件 24 passed、viva lib 397 passed / 1 ignored、full native workspace 46 targets / 656 passed / 1 ignored；本地 release 构建与 smoke 通过，release workflow 已改为 `--features herdr-runtime` 并补 NOTICE/SBOM/herdr license（workflow 本身未执行）。这是**降级导入**：panes 的 cwd、split ratio/focus/zoom、cell pixel size、terminal id、agent/worktree 元数据丢失，Unix-only，Linux/Intel/人工安装/UI 未验证。owner pause/resume/stop 已接。未 merge、未发布、#191 保持开放；详见 [[Herdr-Viva-Integration]] §16 与 `research/herdr-191/inheritance/`。

**历史状态，Keychain 产品选择已被 2026-11-14 要求取代（下文 / Herdr-Viva-Integration §18）：2026-11-11 owner capability 改为进程绑定 anchor + 登录 Keychain（PR #199，open，head `af06697`）**：QA 第二轮复现的独立同 UID sibling 与 self-reparented worker 读取 0600 owner 文件并 pause 的残余，按 owner 裁定 B 不再作为限制接受。每个 host incarnation 生成不落盘的 anchor，由生成 TUI 经继承管道交付；新 TUI reattach 从 macOS 登录 Keychain 读取（空 trusted-app list，需用户在场）；缺失/陈旧/不符固定拒绝并审计，不产生 `native_host_paused`；lineage 拒绝保留为 defense in depth。`native_member_ingress` 9 项含两个残余精确回归与 reattach 成功；必跑 native 套件 33 passed、lib 400 passed / 1 ignored、serial workspace 625 passed / 1 ignored；两个 probe 均 passed（inherited_fd / keychain disabled）。Keychain 用户在场交互与 Linux 新进程 reattach 尚未实跑；默认并行 workspace 的既有 PATH 竞态失败日志保留，不写成全绿。未 merge/发布，#191 保持开放。详见 [[Herdr-Viva-Integration]] §17 与 `research/herdr-191/inheritance/`。

**2026-11-14 产品要求修订（Accepted，实施中）**：Haisu 明确要求移除全部 Keychain 流程，默认启动及新进程 reattach 不要求登录、密码或 Keychain 授权，即使需要实现其他认证目的也不使用 Keychain；此前也明确允许 AI 控制 Viva。上段 Keychain 选择保留为被取代的历史。#191 的当前动作是 `agent/fix-remove-keychain-flow` 分支从 `b6d50a14` 实施与验证：真实 TUI/CLI 默认路径不得靠注入测试凭据或无法重连的禁用开关冒充通过；不得声称本地能力证明 Haisu 本人在场。用户现有钥匙串、数据和活会话不动，grant / 来源记录和仓库合并发布边界保留。实现已提交 [PR #200](https://github.com/zuohaisu/viva/pull/200)，head `ba587a7`；本地默认冷启动、独立 CLI、新进程 TUI reattach 和旧会话接续已实测，当前 PR 的静态审查发现 host incarnation 在 snapshot／凭据读取之间切换的 P2（§18.2），已要求暂勿合并并在同一分支补确定性复现与修复；CI 的已有通过不能替代该交错覆盖。独立项目 QA / 合并 / 安装替换 / 人工视觉仍待完成，不改变 M1 里程碑。见 [[ADR-0012]] 的无 Keychain 补充、[[Herdr-Viva-Integration]] §18 和 [#191 指令记录](https://github.com/zuohaisu/viva/issues/191#issuecomment-6861351266)。

**2026-11-16 UTC 内网安装通道部署补充（取代上一段的未合并／未部署现状，不改写历史）**：Haisu 已合并 PR #200，main `e6754e04` 的 CI 四项 job 均成功。Linux macair-server 的 `/viva/` 通道已发布双架构 `0.3.10`；这是 owner 指定的本地版本元数据覆盖，非 npm／tag／GitHub Release，完整来源、补丁和包哈希见 [[Herdr-Viva-Integration]] §18.3。ARM／Intel 真机均通过真实 HTTPS 旧版安装→新版升级→正式通道安装、全部文件核对和安装后二进制的默认 PTY detach／fresh reattach 验证；未触碰用户数据或活 runtime。旧包及通道备份保留，tailnet-only 和既有其他 Serve 路径不变。人工视觉、真实用户数据迁移和 README 旧 Keychain 描述仍为未验／待处理边界，不能据此宣布 M1 或 #191 完成。

**2026-11-16 UTC #191 P1 开发交付（[PR #202](https://github.com/zuohaisu/viva/pull/202)，head `a0ea321`，未合并）**：Haisu 确认已安装 0.3.10 且打开无 Keychain，并同意 [P0–P5 固定进度评论](https://github.com/zuohaisu/viva/issues/191#issuecomment-6923508186)，当前 dev 先做 P1。native 安装构建的 bare/workbench/open 统一 Herdr；必要顶层领域控制、canonical workspace 和 durable events 不再依赖旧 Host；新 host autostart 复用原 detached-daemon，raw shutdown 在 App 串行队列先结算 owned panes。真实 Intel source-linked 42 native tests、25 native module、625 default workspace（1 ignored）、3726 imported（12 skipped）、40 Pi tests 与四份真实 PTY packet 通过；既有失败／新 fixture 迭代均保留，未把 skipped 或本地通过当 QA。[CI 43924475865](https://github.com/zuohaisu/viva/actions/runs/43924475865) 正在执行，当前 head 独立 QA 和 owner 合并待完成。仅 native 安装入口退役旧 UI，non-native 开发／历史检查链和 legacy library/data readers 保留；README 已修正，用户现有安装未替换。成员 effects／脱敏为 P2、native 升级恢复为 P3、最终包和候选安装为 P4、独立与人工验收为 P5；P4 复用已有安装证据，不重做无关部署。详见 [[Herdr-Viva-Integration]] §19。M1、#191/#187 不退出，不改版本、不发版、不操作用户会话。
