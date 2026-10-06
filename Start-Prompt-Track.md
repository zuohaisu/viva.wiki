# Start Prompt Track（parked）

Status: **Parked supporting track — 默认不再扩展** · Parked: 2026-07-22（[[Goal-Drift-Log]]）

## 这条轨道是什么

2026-07 的一个时期内，本仓库（当时为 AI-Operations）把"通用 Start Prompt / AI Agent 操作系统提示词"的设计与多模型对比当成了工作中心，偏离了当时的 ticket-driven delivery North Star。2026-07-22 该漂移被检测并纠正（[[Goal-Drift-Log]] 2026-07-22 条目）：Start Prompt 研究与对比作为**支撑性资产保留但不默认扩展**。

## 现存资产（保留在主仓库，作为原始研究资产）

| 资产 | 位置 |
| --- | --- |
| 通用 Start Prompt v4 全文 | [`research/Haisu_Universal_Start_Prompt_v4.md`](https://github.com/zuohaisu/viva/blob/main/research/Haisu_Universal_Start_Prompt_v4.md) |
| 行业最佳实践结构调研 | [`research/start-prompt-行业最佳实践结构调研.md`](https://github.com/zuohaisu/viva/blob/main/research/start-prompt-%E8%A1%8C%E4%B8%9A%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5%E7%BB%93%E6%9E%84%E8%B0%83%E7%A0%94.md) |
| 比较方法研究（SPCM） | [`research/Start_Prompt_比较方法研究.md`](https://github.com/zuohaisu/viva/blob/main/research/Start_Prompt_%E6%AF%94%E8%BE%83%E6%96%B9%E6%B3%95%E7%A0%94%E7%A9%B6.md) |
| v4 vs 新版设计分析 | [`research/Start_Prompt_分析报告_vs_新版设计.md`](https://github.com/zuohaisu/viva/blob/main/research/Start_Prompt_%E5%88%86%E6%9E%90%E6%8A%A5%E5%91%8A_vs_%E6%96%B0%E7%89%88%E8%AE%BE%E8%AE%A1.md) |
| 模块化 prompt 源与 eval harness | [`tooling/start-prompt/`](https://github.com/zuohaisu/viva/tree/main/tooling/start-prompt)（core/ modules/ platform/ eval/） |

## 边界

- 这条轨道**不是** Viva 产品的一部分；它与 Viva 的关联仅是历史（同仓库前身）与"prompt 资产可复用"的判断。
- 恢复该轨道需要显式 reprioritization，并记录到 [[Goal-Drift-Log]]。
- 2026-09-27 North Star 变更为 Viva 后（[[Goal-Drift-Log]]），本轨道维持 parked 不变（见 [[Core-Thesis]] §产品形状）。
