**简体中文** · [English](README.en.md)

> 本页属于[Coach × Creator 自营 UGC 系统](../../README.md)。[模块归属](../../docs/module-map.md) · [已确认口径](../../docs/evidence-and-gaps.md)。

# A3 · AI Video Review · AI 视频审核

## 业务问题

大量视频的基础检查占用 Coach 时间，不同人对规则的理解也可能不同。系统将明确规则交给 AI 处理，并把需要进一步判断的内容交给 Coach。

## 处理边界

品牌词拼错、音量前后不一致等明确违反硬性要求的内容，AI 可以直接拒绝。其余需要进一步判断的内容由 Coach 处理，Creator 在平台查看对应结果与反馈。

## 审核与迭代设计

业务类别识别、模板规则匹配、多维度判断与处理结果相衔接。Prompt 按内容类型和维度组织，采用结构化 decision、理由、反例和自检等方法，让结果便于处理与复核。

人工改判和错误案例进入 badcase 库，经过分类后用于后续 Prompt 迭代。结构化输出与判断质量分别评估。

## 效果

在上千条测试中，AI 与人工结论一致率达到 90%+。该指标按结论一致率描述，不改写成其他评测指标。

## 我的工作

Prompt 体系、版本迭代、Prompt Studio 原型、badcase 管理及开发对接；研发团队负责集成和上线。

[返回双端模块](../) · [双端视频协作](../A1-videos-review/) · [返回完整项目](../../)

## 已收回本项目的详细材料

- [01 · Problem & Context](docs/01-problem-and-context.md)
- [02 · System Design · 多步审核链路](docs/02-system-design.md)
- [03 · Anti-Hallucination Strategies · 反 AI 幻觉的 4 大核心策略](docs/03-anti-hallucination.md)
- [04 · Badcase Feedback Loop · 让 AI 越用越准](docs/04-badcase-feedback-loop.md)
- [05 · Results · 量化效果 + 复盘](docs/05-results.md)
- [Sample · Prompt Pattern Example (Abstract)](samples/prompt-pattern-example.md)
