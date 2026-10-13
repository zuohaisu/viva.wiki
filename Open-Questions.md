# Open Questions

本页收集**尚未形成结论**的问题。纪律（[[Core-Thesis]] 诚实约束）：未确定的内容不写成正式结论；研究结论写入 canonical 页面时保留 working-hypothesis 状态；解决后在对应页面记录并从这里移除（留一行 "resolved → 页面" 的轨迹）。

## 产品与技术

1. **记忆后端未裁决**（working hypothesis，非决定）。[[Research-Agent-Memory-Architecture]] 建议"有界工作上下文 + 分层长期记忆 + 策展/有效性规则 + 混合检索"，成品路线优先验证 OpenViking；[[Research-Hermes-Holographic-Memory]] 是轻量基线。没有任何后端被批准接入；Pi context takeover、自动写回、成员/项目映射与失效归档均待受控验证。
2. **Hermes 集成路径 2a 保持开放**（[[ADR-0005]]，Proposed）。以 Hermes skills 子系统为 Viva 技能层实现载体（数据仍落 Viva 自有存储）未被认真评估过；重审触发条件已写明（自建成本超预期 / 可自持有扩展点出现 / 工作流大量发生在 Hermes 内）。
3. **Self-model 容器未交付**。受控取材通道（`AgentContentSubmit`）已建（[[ADR-0012]] §5），但没有已交付的容器、假设治理或演化循环；材料被提交不证明被容器消费或形成记忆。路线见 [[Roadmap]] 研究线。
4. **F01–F04 的独立复验项未闭环**（[[F01-F04-Acceptance]]）：#25 的真实前台输入/目标平台并发验收未进行；B5/R3-N12（外部 fact 采纳无 provider 存在性核验）、B4（session host_pid 生命周期）、B6（停用技能路径分叉与 head TOCTOU）仍记录在案。不能因 issue 关闭而视为已验收。
5. **`contradict` / `fact_feedback` 未接入**：Holographic provider 的冲突候选与反馈接口留待产品裁决（[[Research-Hermes-Holographic-Memory]]）。

## 验收缺口（pending，非 PASS）

6. **[[First-Usable-Version]] 全量验收未执行**：Orca 关闭、≥3 真实任务/worktree、真实 Pi + 第二 CLI、停止隔离、退出恢复的用户演示（[[V12-Final-Acceptance]] §4.4 同项）。
7. **[[V12-Final-Acceptance]] §4**：16 真实 Agent（模型 CLI）同负载峰值采样、Intel macOS 基线、真实 Pi 独立 vs Viva 承载增量对照——缺硬件/凭证/真实负载，保持 pending。
8. **#63 `v05_terminal` CI flake 根因未确认**（PTY resize EBADF，需要 fd 所有权审计）；**#66** 验收工具调用已退役命令。两者是 [[Roadmap]] M1 收口的前置。

## 流程与路线

9. **Roadmap 本身是 Proposed**：四个里程碑（M1–M4）来自 [PR #64](https://github.com/zuohaisu/viva/pull/64) 提案，待 Haisu 评审（[[Roadmap]]）。
10. **V14 范围内排后项**：音效、主题系统、UI 国际化、SSH 多机（后续阶段必须）、kitty 图片协议——跟踪于 issue #49 与 [[ADR-0012]] §6。

## Resident 容器（[[ADR-0013]] 方向已认可，以下细节未定）

11. **成员回调接口是否另提供 MCP 形态**：成员回调接口是成员在会话中途找 Viva 查记忆、写回、读写对话状态、取技能的入口（说明见 [[Resident-Container]] §3.1）。先用现有 `viva` CLI 提供，经 grant 校验；是否另提供 MCP 形态（模型更易发现和调用、不需要 shell）待定。不提供时只影响没有 shell 工具的入口。
13. **不经 Viva 启动的会话如何确定归属成员**：所有会话都回收、归属参与它的成员（已裁定，见下方轨迹）。经 Viva 启动的会话由执行记录确定归属；直接在终端里打开 Claude Code 等产生的会话，按什么确定是哪个成员，待定。各 harness 的会话文件位置与格式需逐一核实。
14. **对话状态的推断方式**：显式切换与入口规则之外的模型判断用什么。候选：Haisu 提出的 Jev 判断模型（Wiki 中 Jev 仅记为可选决策辅助，接口未定义）；或由成员当前的 engine 在会话开头通过回调接口自己申报。待受控验证。
15. **技能权重规则与原则审批入口**：技能没有转正环节，按使用加权、随时间降权、低于阈值即遗忘（已裁定）；具体加权方式、衰减速度、遗忘阈值，以及原则候选的审批入口与节奏，未定（不编造数字）。

## resolved 轨迹

- 12（协调成员的远端写授权）→ resolved 2026-10-14：GitHub 登录态是运行环境的凭据，不属于容器；拿不到 `gh` 登录态时相关工作如实受阻。见 [[ADR-0013]] Decision 8、[[Resident-Container]] §9。
- 13 前半（会话回收范围与隐私）→ resolved 2026-10-14：所有会话都回收，不区分；会话归属参与它的成员，其他成员看不到。见 [[ADR-0013]] Decision 2。
- 15 前半（技能转正门槛）→ resolved 2026-10-14：技能不存在转正，改为权重与遗忘。见 [[ADR-0013]] Decision 6。
- ADR-0013 初稿"修订 ADR-0010 技能归属"→ 撤回 2026-10-14：技能归属团队，成员各有技能集。见 [[ADR-0013]] Decision 7。
