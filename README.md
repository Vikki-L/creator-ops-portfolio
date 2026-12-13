# 品牌 UGC 双端协作系统 · Coach × Creator

**简体中文** · [English](README.en.md)

一条视频改了两版，最新的反馈在哪？一位 Creator 已经结束合作，最后一笔奖励找谁核对？

团队同时活跃的 Creator 最多约 200 位。每周，团队在 TikTok、Instagram 和 YouTube 合计产生约 2,000 条发布记录。过去，创作者（Creator）在 Slack、Discord、WhatsApp 里发链接、问进度、核对薪资。运营人员（Coach）要在聊天记录和表格之间来回找答案，换人接手时还要再查一遍。

我们把反馈留在对应的视频下，把奖励和补发放进当期薪资条。Creator 直接在平台提交、查看和确认，Coach 接手时能看到前一次处理到哪一步。常见问题由机器人先回答，解决不了再转人工。

这套系统已在累计覆盖 **600+ 位 Creator** 的品牌自营 UGC 项目中投入使用。双端平台、机器人、看板与分析模块均已上线。这里分享产品设计、运营规则和脱敏示例，供其他品牌搭建自己的团队时参考。

[看五张原型截图](docs/prototypes.md) · [本地双语导览](docs/tour.html) · [查看 14 个模块如何协作](docs/module-map.md) · [结算交互演示](docs/settlement.html)

## 使用前后，具体改变了什么

| 环节 | 使用系统前 | 使用系统后 |
|---|---|---|
| 结算准备 | 每期约 200 人，算薪、整理与逐人发送核对约需 10 小时 | 算薪、导出及一键发送核对只需**几分钟**，支付另计 |
| 薪资核对 | 在聊天工具中逐人解释金额 | Creator 在平台自助核对明细，结算争议**减少 80%** |
| 日常跟进 | Coach 逐人查看数据、翻记录、追进度 | 自动报告集中呈现进度和表现，每位 Coach 日均**节省约 3–5 小时** |
| 入职与答疑 | 工作人员逐人引导，反复回答常见问题 | Onboarding Bot 跑通 **95%**，其余由人工接手 |
| 视频审核 | 人工逐条检查 | AI 可直接拒绝明确违反硬性要求的内容。上千条测试中，与人工结论**一致率达 90%+** |

以上为原项目的统计与实际观察。发布量按三平台记录合计，同一视频跨平台发布会分别计数。[查看数据口径](docs/evidence-and-gaps.md)

## Creator 和 Coach 如何协作？

[![双端协作全景图，按入职、选题拍摄、投稿审核、发布追踪、周期评估与薪资核对六个环节对照双方的工作。终止合作时先收回脚本库权限，结清款项后再停用账号。](docs/system-map.png)](docs/system-map.svg)

**视频已经通过 AI 检查，为什么还显示需要修改？** 在[原型图解](docs/prototypes.md)里，Mia 根据第一轮意见改好了开场。看过第二版后，Coach 希望她把结尾再多留两秒。把反馈和版本放在一起，Creator 知道这次具体要改哪里，新接手的 Coach 也能直接复核。

[看五张脱敏原型截图](docs/prototypes.md) · [放大全景图](docs/system-map.svg) · [查看系统角色与数据关系](docs/system-overview.md)

## 一条视频跑出来了，这个脚本值得再拍吗？

Creator 在脚本库选用模板，投稿时自动带上模板编号。Coach 从 [Coach Daily Monitor](02-data-dashboards/B1-coach-daily-monitor/) 的视频明细查到编号，再到[模板看板](02-data-dashboards/B4-template-dashboard/)看同一脚本被谁拍过、在哪个平台表现好、换人拍还能不能跑出来。

如果多位创作者都拍出了好成绩，下一轮就保留有效的开场，换场景再试。如果只有一个人表现突出，就回看具体视频，看看是开场、节奏还是演示方式值得借鉴。连续多期表现不好的脚本，由 Coach 决定是否淘汰。

[查看带示例数据的复盘过程](docs/prototypes.md) · [本地交互演示](docs/script-review.html)

## 合作结束了，最后一笔补发怎么办？

如果在结束合作当天就停用所有账号，Creator 到了结算日怎么核对最后一张薪资条？

我们把两件事分开处理。**结束合作时立即收回脚本库等生产资料的权限，款项结清后再停用相关账号。** 中间这段时间，双方仍能按原来的结算节奏处理应付款。

[![薪资条演示。合作已终止，脚本库已回收，款项待核对，相关账号仍保留。](docs/settlement.png)](docs/settlement.html)

在这个虚构示例里，Mia 发现上期的 20 美元补发没算进来。她在 Earnings 提出异议，Coach 查明原因，把补发列在同一张薪资条上。Mia 重新核对后确认 260 美元，这时财务看到的仍是「待支付」。等财务登记款项已结清，运营再停用相关账号。

[下载交互演示文件](docs/settlement.html) · 在 GitHub 文件页选择 **Download raw file**，用浏览器打开即可。示例依据实际流程编写，人物、日期和金额均为虚构，界面为演示设计。

## 其他品牌可以从哪里开始

| 团队遇到的问题 | 可以先做的调整 | 怎么检查是否有效 |
|---|---|---|
| 新人反复问同一批问题 | 从历史消息中整理高频问题，交给机器人回答，保留人工接手入口 | 对比上线前后的入职总时长，再分开看 FYP 录屏提交、热身视频拍摄等步骤 |
| Creator 改完视频还要追问进度 | 把每次提交、反馈和复核留在同一条视频记录下 | 让另一位 Coach 接手，看他能否直接找到最新版本、上次意见和下一步动作 |
| 结算时反复解释奖励 | 每人每期一张薪资条，分列基础报酬、播放奖励、专项奖励和补发 | 分开记录准备耗时、金额异议和实际付款结果，避免把发出核对通知当成支付完成 |

### 哪些判断留给 Coach？

**视频审核。** 品牌词拼错、音量前后不一致等硬性问题，AI 可以直接拒绝。需要进一步判断的内容交给 Coach。人工改判和误判案例用于更新审核提示词。

**账号培养。** 报告每天都能看，团队按周或双周集中评估。我们研究了自有账号和成熟 UGC 竞品的数据，并做了回测。在原项目里，一个账号发布二十多条内容后，Coach 会结合评分和实际表现，判断是否值得继续投入。其他品牌可以用自己的历史数据确定合适的观察期。

## 我的工作

我负责需求与原型设计、业务规则和状态衔接、AI 审核提示词、数据研究与回测、分析框架及相关 Python 脚本。研发团队负责开发和上线。

## 模块与详细材料

| 业务环节 | 模块 |
|---|---|
| 新人加入与答疑 | [C1 Onboarding Bot](03-ai-workflow-automation/C1-onboarding-bot/)、[D2 入职与 FAQ 分析](04-data-analysis-insights/D2-onboarding-analysis/) |
| 投稿、审核与反馈 | [B6 投稿入库](02-data-dashboards/B6-creator-submission-pipeline/)、[A1 双端视频审核](01-coach-creator-dual-platform/A1-videos-review/)、[A3 AI 审核](01-coach-creator-dual-platform/A3-ai-video-review/) |
| 薪资明细、确认与结算 | [A2 Coach 结算](01-coach-creator-dual-platform/A2-internal-payroll/)、[A6 Creator Earnings](01-coach-creator-dual-platform/A6-creator-earnings/) |
| 日常管理与培养 | [B1 Coach Daily Monitor](02-data-dashboards/B1-coach-daily-monitor/)、[B3 周期评分](02-data-dashboards/B3-ambassador-scoring/)、[C2 Coach 助手](03-ai-workflow-automation/C2-coach-assistant-bot/) |
| 内容策略与迭代 | [B4 脚本模板表现](02-data-dashboards/B4-template-dashboard/)、[B2 竞品监控](02-data-dashboards/B2-competitor-monitor/)、[D1 内容效果](04-data-analysis-insights/D1-video-effectiveness/)、[D3 评分方法来源](04-data-analysis-insights/D3-turbo-insights/) |

[系统总览](docs/system-overview.md) · [流程与交接](docs/workflows.md) · [完整模块归属](docs/module-map.md) · [设计决策](docs/design-decisions.md) · [材料来源](docs/consolidation.md)

项目保留原 A/B/C/D 编号，方便查找历史引用。来自五个公开仓库的 25 份材料已按模块归档。完整 PRD、原型、业务代码和原始数据保存在私有归档中。

作者 [LIU Zibing / Vikki](https://github.com/Vikki-L)
