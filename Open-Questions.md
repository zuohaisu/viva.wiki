# Open Questions

本页收集**尚未形成结论**的问题。纪律（[[Core-Thesis]] 诚实约束）：未确定的内容不写成正式结论；研究结论写入 canonical 页面时保留 working-hypothesis 状态；解决后在对应页面记录并从这里移除（留一行 "resolved → 页面" 的轨迹）。

## 产品与技术

1. **Rust 原生记忆之后的研究 / 启用问题**（存储选型与基础实现已完成，不再是未裁决的实现前置）。**2026-10-14 决定**（[[Goal-Drift-Log]]、[viva#109](https://github.com/zuohaisu/viva/issues/109)）：Viva 的记忆存储为 Rust 原生（SQLite + FTS 三字母 + 最小 HRR），不依赖 Hermes；Viva 与 Hermes 记忆分开，保留以后吸收 Hermes 记忆的可能（来源字段 `hermes:<db>#<fact_id>` 与内容哈希规则已写入仓库文档；导入命令未实现）。**2026-10-15 交付**（[viva#131](https://github.com/zuohaisu/viva/issues/131)）：已删除 Python Hermes 适配器；F04 `viva memory …` 在无 Hermes、无 Python 环境可用；旧 `legacy_hermes` link 行保留且不可检索。仍未定的：OpenViking 是否还做受控比较、自动召回与写回、是否将原生记忆作为默认后端；Pi context takeover 与真实 Pi 端到端仍待独立复验（[[F01-F04-Acceptance]]）。[[Research-Agent-Memory-Architecture]] 与 [[Research-Hermes-Holographic-Memory]] 仍是比较与研究背景，不构成当前运行依赖。
2. **Hermes 集成路径 2a 保持开放**（[[ADR-0005]]，Proposed）。以 Hermes skills 子系统为 Viva 技能层实现载体（数据仍落 Viva 自有存储）未被认真评估过；重审触发条件已写明（自建成本超预期 / 可自持有扩展点出现 / 工作流大量发生在 Hermes 内）。
3. **Self-model 容器未交付**。受控取材通道（`AgentContentSubmit`）已建（[[ADR-0012]] §5），但没有已交付的容器、假设治理或演化循环；材料被提交不证明被容器消费或形成记忆。路线见 [[Roadmap]] 研究线。
4. **F01–F04 的独立复验项未闭环**（[[F01-F04-Acceptance]]）：#25 的真实前台输入/目标平台并发验收未进行；B5/R3-N12（外部 fact 采纳无 provider 存在性核验）、B4（session host_pid 生命周期）、B6（停用技能路径分叉与 head TOCTOU）仍记录在案。不能因 issue 关闭而视为已验收。
5. **历史 Holographic 的 `contradict` / `fact_feedback` 借鉴**：原 provider 已被 Rust 原生实现取代，这些接口是研究背景，不作为现行运行依赖或必做兼容工作；若出现真实产品需求再裁决（[[Research-Hermes-Holographic-Memory]]）。

## 验收缺口（pending，非 PASS）

6. **[[First-Usable-Version]] 全量验收未通过**：#27 已有三路 Codex 部分记录，人工验收按失败结束；后续转 #156，0.3.8 / 0.3.9 仍未通过。原目标包括：Orca 关闭、≥3 真实任务/worktree、真实 Pi + 第二 CLI、停止隔离、退出恢复的用户演示（[[V12-Final-Acceptance]] §4.4 同项）。
7. **[[V12-Final-Acceptance]] §4**：16 真实 Agent（模型 CLI）同负载峰值采样、Intel macOS 基线、真实 Pi 独立 vs Viva 承载增量对照——缺硬件/凭证/真实负载，保持 pending。
8. **当前启动缺陷**：#133 / #134（0.3.7 报告，当前 main 待复现）；路线见 [[Roadmap]]。

## 流程与路线

10. **V14 范围内排后项**：音效、主题系统、UI 国际化、SSH 多机的真实环境验收（#155 / PR #159 已有实现）、kitty 图片协议——跟踪于 issue #49 与 [[ADR-0012]] §6。

## Resident 容器（[[ADR-0013]] 方向已认可，以下细节未定）

16. **技能衰减轨道的判断标准**：每个技能只按会话数或自然时间中的一种衰减（[[Resident-Container]] §7.1）；如何判断一个技能该走哪条轨道尚未确定，可能作为一条 principle，Haisu 2026-10-14 表示另行商量。在此之前默认走会话轨，可由 Haisu 为单个技能指定时间轨。

## resolved 轨迹

- 8 的旧前置（#63 / #77 的 PTY 与交互故障，#66 / #101 的旧 CLI / Pi SDK 故障）→ PR #126 / #103 已交付关闭，2026-10-18 核对；不再作为当前阻塞。

- 9（Roadmap 本身是 Proposed）→ resolved 2026-10-14：Haisu 在 viva#100 接受 [[Roadmap]]，去掉 Proposed。
- 12（协调成员的远端写授权）→ resolved 2026-10-14：GitHub 登录态是运行环境的凭据，不属于容器；拿不到 `gh` 登录态时相关工作如实受阻。见 [[ADR-0013]] Decision 8、[[Resident-Container]] §9。
- 13 前半（会话回收范围与隐私）→ resolved 2026-10-14：所有会话都回收，不区分；会话归属参与它的成员，其他成员看不到。见 [[ADR-0013]] Decision 2。
- 15 前半（技能转正门槛）→ resolved 2026-10-14：技能不存在转正，改为权重与遗忘。见 [[ADR-0013]] Decision 6。
- ADR-0013 初稿"修订 ADR-0010 技能归属"→ 撤回 2026-10-14：技能归属团队，成员各有技能集。见 [[ADR-0013]] Decision 7。
- 11（成员回调接口形态）→ resolved 2026-10-14：先用现有 `viva` CLI，遇到没有 shell 的入口时再加 MCP。见 [[ADR-0013]] Decision 9、[[Resident-Container]] §3.1。
- 13（不经 Viva 启动的会话的归属）→ resolved 2026-10-14：无法自动认定，成员身份只能通过 Viva 启动；另提供会话归类导入，由 Haisu 把历史会话归到某个成员。见 [[ADR-0013]] Decision 2、[[Resident-Container]] §5.2。
- 遗忘是否物理删除 → resolved 2026-10-14：不删除，退出成员技能集，保留在团队技能库，随时可找回。见 [[ADR-0013]] Decision 6。
- 15（技能权重规则与原则审批入口）→ resolved 2026-10-14（Multica TFHS-49）：真正读取才算使用，成功 1.0 / 失败 0.25；权重存状态值、每次使用后更新；每个技能按会话数或自然时间中的一种衰减（判断标准见第 16 条）；阈值 0.1、容量 30、每次会话投影 10；写入 `soul.md` 的本命技能不可遗忘；成员可自行找回或领取团队技能；原则每周汇总，在 Viva 内审批。见 [[ADR-0013]] Decision 6、[[Resident-Container]] §7.1–7.2。
- 14（Jev 接入与本地优先）→ resolved 2026-10-14：Jev 只代表判断类模型，可换同类模型；云端调用与本地优先不矛盾（本地优先指状态与资产本机持有）。见 [[ADR-0013]] Decision 5、[[Resident-Container]] §6。

> 状态维护（2026-10-18，[#186](https://github.com/zuohaisu/viva/issues/186)）：依据实时 issue / PR / 合并与既有验收记录修正过期状态；本轮未运行产品测试或真实验收，历史证据不升级为当前 PASS。
