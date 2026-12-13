**简体中文** · [English](README.en.md)

> 本页属于[Coach × Creator 自营 UGC 系统](../../README.md)。[模块归属](../../docs/module-map.md) · [已确认口径](../../docs/evidence-and-gaps.md) · [原型图解 · 批次明细与个人收入核对](../../docs/prototypes.md)。

# A2 · Internal Payroll · Coach 侧结算管理

## 原流程中的问题

Coach 在表格中计算视频报酬、播放奖励及调整项，再回到聊天工具逐人核对金额。Creator 也要通过消息了解明细，结算准备和沟通占用大量时间。

## 与 Creator Earnings 的协作

每个结算周期约 200 位 Creator，每人一张薪资条，基础报酬、view bonus、reward 和补发等在同一条目中展示。Coach 生成、核对和处理明细，一键发送给 Creator；Creator 在 A6 Earnings 页面确认或提出异议。

算薪、导出与发送确认由约 10 小时降至几分钟，来自实际观察；实际支付单独处理。历史结算节奏为双周。

## 核心设计

- 明确结算周期与内容归属，按分级和规则计算。
- Creator 自助确认，调整项保留理由。
- 结算模块读取分级状态，与上游评级管理衔接。
- CSV 批次导出与支付结果分别跟踪；不同支付路径保留人工处理入口。
- 终止合作后，应付款仍按正常节奏结清；资料权限立即停用，相关账号在结清后停用。

历史材料中另有超期规则及边界条件，保留在下方详细材料中；项目正文采用本轮确认的运营口径。

## 效果

- 每周期约 200 位 Creator 通过平台核对薪资，无需回到聊天工具完成确认。
- 算薪、导出和发送确认的准备耗时由约 10 小时降至几分钟。
- Creator 自助确认后，结算争议减少 80%。

## 我的工作

PRD、业务规则、字段与边界条件、Coach 端原型、导出脚本及与 A6 的衔接；与研发和财务对接，由研发开发上线。

[返回双端模块](../) · [Creator Earnings](../A6-creator-earnings/) · [返回完整项目](../../)

## 已收回本项目的详细材料

- [01 · Problem & Context](docs/01-problem-and-context.md)
- [02 · System Design · 系统设计（脱敏概览）](docs/02-system-design.md)
- [03 · Edge Cases · 容错、风控与跨境分流](docs/03-edge-cases.md)
- [04 · Results · 业务影响 + 复盘](docs/04-results.md)
