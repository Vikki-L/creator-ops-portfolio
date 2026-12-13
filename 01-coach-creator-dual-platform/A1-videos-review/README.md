**简体中文** · [English](README.en.md)

> 本页属于[Coach × Creator 自营 UGC 系统](../../README.md)。[模块归属](../../docs/module-map.md) · [已确认口径](../../docs/evidence-and-gaps.md) · [原型图解 · 视频列表与两版审核反馈](../../docs/prototypes.md)。

# A1 · Videos & Review · 视频审核与反馈

## 原流程中的问题

Creator 通过 Slack、Discord、WhatsApp 等聊天工具提交视频、询问进展，Coach 在消息中给反馈。视频与修改意见分散，Creator 要翻历史消息，新 Coach 也难以继承之前的审核记录。

## 两端如何协作

Creator 在平台提交视频、查看审核状态与反馈，再根据意见修改。Coach 在审核工作台查看待处理内容、给出反馈并复核。AI 对明确硬性问题可以直接拒绝，需要进一步判断的内容交给 Coach。

两端沿同一条内容记录工作，保留提交、反馈与后续处理的关联。

## 已有设计

- Coach 侧：待审列表、状态流转、批量打分、模板化回复、badcase 标记与复审。
- Creator 侧：我的视频按时间归档，查看审核结果、评分、反馈与 AI 提示。
- 关联信息：视频链接、平台、发布时间、模板 ID、审核结果与奖励标记。

## 使用规模与效果

团队累计覆盖 600+ 位 Creator，同时活跃最高约 200 位；每周约 2000 条 TikTok、Instagram、YouTube 发布记录合计。整体协作流程实际观察到 Coach 日均节省约 3–5 小时。

## 我的工作

双端 PRD、HTML 原型、字段和状态设计，以及开发对接、验收与迭代；研发团队负责开发上线。

[返回双端模块](../) · [返回完整项目](../../)
