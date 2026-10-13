# Resident 容器

Status: **方向 Accepted**（Haisu，2026-10-13，Multica TFHS-34 讨论后确认"方向认可"）· 边界级决策见 [[ADR-0013]] · **Implementation：未实现** · 本页字段、目录与工具名为设计提案，随实现与受控验证演进。

> **Provenance** — 来自 Multica 任务 TFHS-34「关于 viva 中 ai 个体的容器」（2026-10-13）：Haisu 提出畅想（记忆、状态、自进化、多个体、技能同步、Samuel 中枢），Agent 给出结构方案，Haisu 回复"方向认可"。本页把讨论结论对齐到 Viva 现有本体（[[Core-Thesis]]、[[Domain-Model]]、[[ADR-0010]]、[[ADR-0012]]、[[Research-Agent-Memory-Architecture]]）后固化；与现有裁决冲突处已在 [[ADR-0013]] 显式处理，未决处列入 [[Open-Questions]]。

## 1. 一句话

**AI 成员（Resident）是一份由 Viva 持有的数据，而不是一个进程；模型（Cognitive Engine）是外接的思考器官，agent 软件（Worker / harness）是借来的手脚。** 容器负责两个方向：会话开始时把成员**投影**进 harness，会话结束后把发生的事**回收**回成员。投影与回收的适配器做好了，成员就不依赖任何具体模型或 agent 软件。

这是 [[Core-Thesis]] "The member must exist before the member thinks" 与 "Session dies. Resident persists." 的具体化，不是新的产品方向。

## 2. 讨论用语 → Viva 术语

| 讨论中的说法 | Viva 术语 | 说明 |
| --- | --- | --- |
| AI 个体（Samuel、Deven、Alice、Oliver、Victor） | **Resident** | 名字是配置数据，不是代码（`Viva ≠ Samuel`） |
| LLM（Claude / GPT / DeepSeek / Kimi） | **Cognitive Engine** | 可替换器官 |
| agent 软件（pi、Hermes、Codex、Claude Code…） | **Worker / harness** | 可替换工具；首版检测范围见 [[ADR-0012]] §5 |
| 容器 | Viva 的 **Resident 资产层**（身份 + 时间轴 + 技能 + 投影/回收） | 不是另一个服务或另一套成员系统 |
| 记忆 | experience（原始）→ knowledge（策展后） | 五层不变量 `raw event ≠ experience ≠ memory ≠ self-model ≠ identity` 不变 |
| 状态（谈工作 / 谈个人） | **对话状态（Engagement State）**，新概念 | 见 §6；不要与 Workspace（长期语境）混用 |
| 自进化（principle / skill） | 分层策展：记忆 / 技能 / 原则 | 见 §7 |
| Neo 式下载技能 | 技能安装（复制 + 溯源 + 适配 + 试用） | 见 §8 |

与 [[ADR-0012]] §5 的关系：该处"自模型容器经受控通道取材、自行判定是否保存"的职责，由本容器的回收与策展承担；self-model 本身仍按 `self_model_candidate` 规则只记录、不自动演化（[[Open-Questions]] 第 3 条继续成立）。

## 3. 总体结构

```mermaid
flowchart LR
  subgraph Harness["Worker / harness（可替换）"]
    PI[pi]
    CC[Claude Code]
    CX[Codex]
    HM[Hermes]
  end
  subgraph Viva["Viva：Resident 资产层"]
    ING[回收：受控申报 + session 取材] --> EXP[experience]
    EXP --> CUR[策展 / 准入门]
    CUR --> KN[(knowledge · skills · principles)]
    KN --> EVO[分层进化] --> KN
    ST[对话状态] --> PROJ[投影：上下文装配]
    KN --> PROJ
    ID[identity：role / engine / tools] --> PROJ
    API[成员回调接口<br/>recall / remember / state / skill]
    KN <--> API
  end
  Harness -- 申报 / 会话记录 --> ING
  PROJ -- 指令文件 / 技能目录 / 工作包 --> Harness
  Harness <-- 运行时调用（经 grant 校验） --> API
```

## 4. 成员资产的组成

每个成员拥有以下资产（落点遵循 [[ADR-0011]]：SQLite 保存状态与关系，普通文件保存正文；各事实只有一个权威来源）：

| 资产 | 内容 | 变化速度 | 现状 |
| --- | --- | --- | --- |
| identity | 名字、role、engine 绑定、tools、人格与职责边界说明 | 几乎不变，Haisu 显式修改 | role/engine/tools 已实现；人格说明文件未实现 |
| principles | 从经验中沉淀、经 Haisu 批准的工作原则 | 慢 | 未实现（新增类别，见 §7） |
| skills | 成员自己的可执行程序，SKILL.md 格式 | 中 | skill 条目已实现（团队归属）；成员归属见 §8 |
| knowledge | personal_memory、self_model_candidate 等策展条目 | 中 | 已实现手工策展 + provenance + usage |
| experience | journal 与执行日志、回收的会话记录 | 快，只追加 | journal 已实现；session 回收未实现 |
| 对话状态 | 当前 domain / project / 对话对象 / 活动 | 每次会话 | 未实现 |

正文以人可读的开放格式保存，便于直接阅读、修改、用版本历史看到"成长"的 diff，以及回滚一次坏的进化。索引（FTS、向量、访问统计）是派生数据，可以重建。具体记忆后端仍未裁决（[[Open-Questions]] 第 1 条），本页的契约不依赖某个后端。

## 5. 记忆

### 5.1 最小记忆单元

一条文本记忆至少要回答四类问题。这与 [[Research-Agent-Memory-Architecture]] §5.2 的需求清单一致：

1. **内容**：一句话摘要（用于检索和装配）+ 正文（经过、原因、结论、后续）。
2. **作用域**：属于谁（ADR-0010 的 owner 类别）、在什么对话状态下应被激活（domain / project / 相关的人）。
3. **时间与溯源**：何时发生、何时失效或被哪条取代、来自哪次执行或哪段会话（harness + 会话标识 + 轮次范围）。
4. **权重与状态**：重要性及理由、可信度、生命周期（active / superseded / archived / retracted）、真实使用记录。

参考字段（提案，实现时以后端已有能力为先，不强制新 schema）：

```yaml
id: mem_2026-10-13_0007
kind: personal_memory          # ADR-0010 的归属类别
owner: samuel
form: episode                  # episode 事件 | fact 事实 | preference 偏好 | reflection 反思
summary: "与 Haisu 决定 TFHS 改为先独立 QA 再合并"
scope: { domain: work, project: tfhs, people: [haisu] }
time: { occurred_at: 2026-10-13T22:30+08:00, valid_until: null }
source: { execution: exe_…, harness: claude-code, session: "…jsonl", turns: [41, 58] }
importance: { score: 0.8, reason: "Haisu 明确强调" }
confidence: 0.9
status: active
links: { supersedes: [mem_2026-10-02_0003], derived_from: [] }
used_in: []                    # 复用证据，ADR-0010 规则不变
```

### 5.2 管线

1. **回收（取材）**：两种来源。一是 [[ADR-0012]] §5 的受控申报，二是读取 harness 自己保存在本机的会话记录（如 Claude Code、Codex 的 JSONL 会话文件；各 harness 的实际位置与格式在实现时逐一核实）。每个 harness 一个适配器，统一转成"轮次序列 + 归属"。回收内容只进入 experience，**不自动成为 memory**。
2. **策展**：会话结束后（或批处理时）由模型提出候选：拆分事件、与已有条目比对后给出新增 / 更新 / 取代 / 忽略建议。候选经过 [[Temporal-Model]] §5 的准入门（复现、意外、强调、再推导成本高）才写入；写入必须带 provenance。
3. **召回**：先按授权与 owner 范围过滤，再按对话状态过滤，然后做精确字段 / FTS / 可选向量检索，按相关性、明确重要性、时效排序，最后在 token 预算内装配。分两条路：会话开始时预装配一小份，会话中由成员通过回调接口按需检索。

### 5.3 不进记忆的东西

外部系统里本来就有权威来源的动态事实，例如 issue 状态、PR 是否合并、任务与执行状态、授权，**不存成记忆，每次实时查询**。记忆只保存解释与决策：为什么这么定、Haisu 偏好什么、上次哪个方案失败了。否则记忆会与现实冲突。

## 6. 对话状态（Engagement State）

对话状态是一个小结构，决定这次会话激活哪些记忆和技能：

```json
{ "domain": "work", "project": "tfhs", "interlocutor": "haisu",
  "activity": "progress_review", "since": "2026-10-13T23:00+08:00" }
```

- **识别**：显式切换（"聊点私事"、`state personal`）优先；否则由入口（哪个仓库、哪个 Task、哪个对话入口）与开场内容推断。推断结果可以展示给 Haisu 并纠正。
- **作用**：对召回、技能挂载、表达方式做过滤。**只能收窄，不能放宽** [[ADR-0010]] 的可见性边界：个人记忆依然不会进入其他成员的任务；工作状态下不召回 personal 域的条目。
- **留痕**：状态切换记为一条 experience，使成员能回答"我们上次聊到哪了"。
- 与 Workspace 的区别：Workspace 是空间轴上的长期工作语境；对话状态是一次会话里"现在在谈什么"。两者正交。

## 7. 分层进化

参考 Hermes 的学习闭环（复杂任务完成后生成技能，并在后续使用中改进技能；见 [[Research-Hermes]]），作为设计借鉴，不是依赖（[[ADR-0005]] 选项 3）。分三层，速度与审核力度各不相同：

| 层 | 产物 | 触发 | 晋升 / 审核 |
| --- | --- | --- | --- |
| 记忆 | knowledge 条目 | 每次会话后的策展候选 | 准入门 + provenance；可撤回 |
| 技能 | 成员的 SKILL.md | 多步骤任务成功完成，或同类任务反复出现 | 自动生成为**试用**状态；有真实使用记录（`used_in`）且结果成功若干次后转为 active；可停用 |
| 原则 | 成员的 principle 条目 | 定期反思：从多条 experience 总结规律（例如"多轮开发-测试往返通常意味着需求不清"） | **必须由 Haisu 批准**；可由协调成员汇总候选后提交审批；永不自动晋升 |

共同纪律：

- 每次进化（新技能、技能修改、原则变更）都留版本记录，附依据（来自哪些 experience / 执行）。效果变差可以回滚。
- [[Core-Thesis]] 诚实约束不变：没有使用记录不叫"已复用"，未经批准的原则不叫"学到了"；未实现的进化能力不出现在 UI 与文案中。
- `self_model_candidate` 的规则不变（只记录、永不自动晋升）。principle 是规范层的工作原则（"我应该怎么做事"），不是关于成员自身的假设，两者分开存放。

## 8. 多成员：隔离与技能同步

- **隔离**：每个成员的记忆、技能、原则互相独立；成员回调接口按调用方的执行归属只开放该成员的数据（与 grant 校验同一入口）。
- **共享层**：`project_knowledge` 与 `team_knowledge` 的规则不变；另有团队技能库，存放可被安装的技能。
- **技能安装（Neo 式下载）**：把一个技能从另一成员或团队技能库装到目标成员，例如把 Deven 的 PR 审查技能装给 Alice。实现上是复制 SKILL.md，外加三件事：
  1. 记录来源与版本（来源技能更新后可以提示同步）；
  2. 由目标成员按自己的 identity 与工具环境做一次适配改写（Alice 的测试工具与 Deven 不同）；
  3. 进入试用状态，按 §7 的使用证据转正。
- **记忆不直接复制，技能可以共享**：经验要在成员间传递时，先提炼成技能或 team_knowledge 再共享，不拷贝别人的个人记忆。

这一节修订了 [[ADR-0010]] 中"skill 归属团队"的规则，见 [[ADR-0013]]。

## 9. 协调成员作为中枢（Samuel 场景）

目标体验：Haisu 打开 Viva 问 Samuel"昨晚工作进度如何"，Samuel 回答哪些 issue 在等合并、哪些被 block 需要人工介入、哪些经历了多轮开发-测试；Haisu 修正策略后，Samuel 修订文档与 issue，并协调 Deven / Alice / Oliver / Victor。

拆解：

1. 对话状态切到 `work / progress_review`；
2. **实时查询**：通过 Viva 的 Task / Execution 记录与 GitHub 连接器取得等待合并、blocked、多轮往返（按评论轮次或状态反复变化判断）的项；
3. **记忆补充**：召回之前定下的策略与决定，解释某个 issue 为什么卡住；
4. **执行修正**：Haisu 给出新方向后，Samuel 把决定写成 knowledge 条目；需要别人执行时，在 Haisu 授予的 grant 范围内派发（[[ADR-0007]]，子 grant 不得放大）。

**issue 系统是成员之间的共享黑板**，不另造任务系统；成员之间的直接消息只用于协商，结论落回 Task / issue。修订 GitHub issue 属于远端写操作，当前 GitHub 连接器只读，是否以及如何纳入可授予 action 见 [[Open-Questions]]。

## 10. 实现路线（提案）

与 [[Roadmap]]（整体仍为 Proposed）的对应关系：

| 阶段 | 内容 | 退出证据 | 对应里程碑 |
| --- | --- | --- | --- |
| C0 投影 | 成员 identity 说明文件；把 identity、精选知识与技能渲染进 Pi 与至少一个第二 harness 的指令文件与技能目录 | 同一成员在两个 harness 中表现出一致的职责与约束 | M2 |
| C1 回收 | Claude Code、Codex 会话适配器；experience 归档；策展候选；FTS 召回 | 一次真实会话的结论能在下一次另一 harness 的会话中被召回并有 usage 记录 | M2 |
| C2 成员回调接口 | recall / remember / state / skill 查询，作为现有 CLI / socket 授权面的薄封装（是否提供 MCP 形态待定） | 两个 harness 通过同一接口读写同一成员的资产，越权调用被拒绝并留痕 | M2 |
| C3 状态与反思 | 对话状态识别与过滤；定期反思生成技能候选与原则候选 | 工作状态下零个人条目召回；原则候选经 Haisu 批准后生效 | M2 / 研究线 |
| C4 多成员与技能库 | 技能安装、适配、试用；协调成员晨报流程 | 一个技能从成员 A 安装到 B 并在 B 的真实任务中被使用 | M3 |

每个阶段都沿用 [[Core-Thesis]] 的进度定义：以真实证据衡量，不以功能数量衡量。

## 11. 风险与对策

| 风险 | 对策 |
| --- | --- |
| 记忆污染：错误结论写入后被反复召回 | 保留溯源与可信度；支持撤回与取代；冲突时同时展示来源与时间，不融合成模糊摘要 |
| 进化漂移：技能或原则越改越偏 | 原则必须人工批准；技能有试用期；所有变更可回滚 |
| 成本 | 策展与反思用便宜模型批处理，不在每轮对话中调用；成本按 [[Research-Agent-Memory-Architecture]] §6 的方法记录后估算 |
| 隐私 | personal 域默认私有，不进入团队共享层，工作状态下不召回；回收的会话记录先脱敏再落盘 |
| 与现实冲突 | 动态事实一律实时查询，不从记忆中读取 |

## 相关页面

[[ADR-0013]] · [[ADR-0010]] · [[ADR-0012]] · [[Domain-Model]] · [[Temporal-Model]] · [[Research-Agent-Memory-Architecture]] · [[Research-Hermes]] · [[Open-Questions]] · [[Roadmap]]
