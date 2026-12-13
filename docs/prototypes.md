# 从一条返修视频到一张薪资条

**简体中文** · [English](prototypes.en.md)

[返回项目首页](../README.md) · [双端全景图](system-map.svg) · [流程与交接](workflows.md)

以下五张图截自项目的历史 HTML 原型。为便于对照，使用同一组虚构人物与数据，调整了部分字段、文案和展示范围。请按产品设计示例阅读，原项目效果见[统计口径](evidence-and-gaps.md)。

## 01 视频过了 AI 检查，为什么还要改？

Mia 打开 **Needs revision**，发现自己的桌面布置视频旁同时写着 **Pass** 和 **Needs revision**。这里有两个问题。AI 检查的项目过了吗？Coach 看完这版后，还希望她改什么？

![Creator 端视频列表，DEMO_07 第二版的 AI 结果为 Pass，当前状态为 Needs revision](screens/videos.png)

点进 **Details**，两次提交、AI 检查结果和 Coach 留言都按版本排列，最新一版置顶。

- **第一版**用了很长的自我介绍。Coach 建议先展示布置好的桌面，再讲过程。
- **第二版**第一秒就展示了成品。Coach 认可新开场，要求结尾多停留两秒，让观众看清最终效果。

<img src="screens/feedback.png" width="520" alt="同一条视频两次提交的记录，第二版保留新开场，结尾需要多停留两秒">

换一位 Coach 来复核，他也能从记录里看到开场已经改好。这次可以把注意力放在结尾，Mia 也不用重新解释上一轮沟通。

这是发布前返修的例子。原项目还支持记录已发布的内容。对品牌词拼错等明确违反硬性要求的情况，AI 可以直接拒绝。

[双端审核 A1](../01-coach-creator-dual-platform/A1-videos-review/) · [AI 判断边界 A3](../01-coach-creator-dual-platform/A3-ai-video-review/)

## 02 Coach Daily Monitor · 今天该先跟进谁？

![Coach 日常看板的创作者卡片，显示昨日发布数、播放量、互动率和预估成本](screens/monitor.png)

Coach 打开昨日看板，发现 Creator C 的发布数是 0。可以先核对当天是否排了发布任务，再查视频是否还在返修、已发布链接有没有登记。单凭一天的数字，无法判断这个账号是否值得继续培养。

**日常跟进看人，培养决策还要看账号。** 看板把同一个人的多个账号汇总在一张卡片里。到了周度或双周评估，Coach 再分账号看积累的内容量和表现。原项目通过回测选择在单个账号发布二十多条时做阶段判断。

[Coach Daily Monitor · B1](../02-data-dashboards/B1-coach-daily-monitor/) · [周期评估 B3](../02-data-dashboards/B3-ambassador-scoring/) · [评分研究 D3](../04-data-analysis-insights/D3-turbo-insights/)

### 一条视频表现好，下周还要再拍这条脚本吗？

Mia 昨天两条视频合计 18,500 次播放。点开[脚本复盘交互示例](script-review.html)，可以看到一条拿到 16,200 次播放，另一条只有 2,300 次。这个差异在个人汇总里看不到。

1. **从脚本到投稿**　Creator 在 Template Library 看参考视频、拍摄重点和完整脚本。点「Use this template」后，投稿页自动带入模板编号。这个编号标记选用的脚本模板，无法说明成片逐句采用了哪些文案。
2. **从视频回到脚本**　Coach 在 Daily Monitor 的 Video Detail 里查 Template 列。在模板看板按编号和平台查看匹配视频数，再展开创作者、视频链接、发布时间、播放量和互动率。多平台发布要分开看。
3. **从表现到下一轮拍摄**　先看有多少人拍过，再看播放量中位数、达标比例以及结果是否集中在某一位创作者身上。迭代后的脚本用新编号区分，避免把新旧表现混在一起。

| 示例模板 | 连续两期达标数 | Coach 怎么判断 |
|---|---|---|
| T07 先看成品，再拆步骤 | 6/12 → 8/12 | 三位创作者都有达标作品，保留结构，换场景继续拍 |
| T08 先提问题，再做实测 | 4/12 → 3/12 | 最近一期达标作品都来自 Mia，回看片头，调整后换人验证 |
| T09 从产品参数讲起 | 1/12 → 0/12 | 核查匹配和发布情况后淘汰旧版，保留历史记录 |

以上数字和处理建议为虚构示例。这里只比较 TikTok 视频发布后七天内能否达到 5,000 次播放，昨天刚发布的作品暂不计入。团队可按平台、内容类型和观察期确定自己的标准。最终由 Coach 决定继续拍、改版或淘汰。

[投稿与模板关联 B6](../02-data-dashboards/B6-creator-submission-pipeline/) · [模板看板 B4](../02-data-dashboards/B4-template-dashboard/) · [视频效果分析 D1](../04-data-analysis-insights/D1-video-effectiveness/)

## 03 双方核对的是同一笔钱吗？

看下面两张图里 **11 月 1 日至 14 日** 的同一张薪资条。Mia 提出的补发已经计入，正在等她确认。

### Coach 端看整批进度

![内部结算管理原型，四人共 640 美元，二人待确认、二人待付款，Mia 为 260 美元](screens/payroll.png)

这一批有两人待确认、两人待付款。第一行是 Mia，基础报酬 180 美元、播放奖励 40 美元、其他款项 40 美元，共 260 美元。Coach 可以分别跟进还没核对的人和已确认待付款的人。

### Creator 端看自己的明细

![Creator Earnings 原型，Mia 待确认的合计为 260 美元，其他款项包括奖励和补发各 20 美元](screens/earnings.png)

Mia 打开 Earnings，能看到 40 美元的其他款项里，20 美元是专项奖励，另外 20 美元是上期补发。她确认 260 美元后，财务仍需处理支付。如果已经结束合作，团队等款项结清后再停用相关账号。

[Coach 结算 A2](../01-coach-creator-dual-platform/A2-internal-payroll/) · [Creator 收入 A6](../01-coach-creator-dual-platform/A6-creator-earnings/) · [补发异议交互演示](settlement.html)

---

截图保留了原型的主要界面布局。人员、账号、内容、日期、反馈、分数和金额均为演示数据，部分内部列和操作已隐藏。结算周期统一按双周示例展示。交互演示为本次整理时新做的说明页，独立于历史原型。
