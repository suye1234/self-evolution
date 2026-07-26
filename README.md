# AI Self-Evolution

AI 自进化不是让模型不受约束地修改自己，而是让 AI 系统在具体业务中，从历史结果和人工反馈中识别错误、提炼经验，并让经过评测的经验安全地改变未来行为。

核心模型：

```text
┌──────────────────────────────┐
│          Governance          │
└──────────────────────────────┘
Memory -> Learning -> Evolution
```

- **Memory**：记录发生过什么。
- **Learning**：解释为什么出错，提炼可泛化经验。
- **Evolution**：让经过评测的经验改变查询、推理、工具、工作流或决策。
- **Governance**：约束证据、审批、灰度、监控、审计与回滚。

知识库只覆盖 Memory 的一部分。完整的自进化系统还需要实时业务上下文、案例记忆、决策策略、反馈、评测和受控发布。

## 适用场景

- 运维 Agent 从误报和事故结果中改进诊断与告警判断；
- Slack Bot 从错误回答中改进意图识别、查询规划和来源选择；
- 代码 Agent 从测试、Review 和线上回归中改进实现与验证流程；
- 客服、风控、数据分析等 Agent 在各自业务约束下积累决策经验。

## 文档

- [AI 自进化：从经验存储到受控的行为改变](docs/self-evolution-framework.md)
- [Memory v1：运维告警案例记忆设计](docs/plans/2026-07-27-memory-v1-design.md)
- [Memory v1 实施计划](docs/plans/2026-07-27-memory-v1-implementation.md)
- [文档设计](docs/plans/2026-07-27-self-evolution-framework-design.md)
- [实施计划](docs/plans/2026-07-27-self-evolution-framework-implementation.md)

## 项目状态

当前仓库首先沉淀方法论。它定义自进化系统应解决的问题、通用架构、业务协议和安全边界，不代表已经提供可运行的通用实现。
