**简体中文** · [English](README.en.md)

> 本页属于[Coach × Creator 自营 UGC 系统](../../README.md)。[模块归属](../../docs/module-map.md) · [已确认口径](../../docs/evidence-and-gaps.md)。

# B3 · Ambassador Scoring · 校园大使潜力评分

> ⭐ Python 自研评分模型 · 累计评估 600+ 位 Creator · 研究与回测支持 Coach 周期性决策

## 🎯 The Problem

Coach 团队凭经验判断该不该清退某位大使，缺乏量化标准：
- "感觉这人不行了" 是经验判断，但没有数据支撑
- 累计 600+ 位大使**需要统一的评估依据**
- 不同 Coach 的判断标准不一致

需要一套**统一的量化评分体系**辅助决策。

## 💡 The Approach

### 评分模型（Python 自研）

**评分维度**：
| 维度 | 说明 |
|------|------|
| max views | 历史最高播放 |
| median views | 视频播放中位数（看稳定性）|
| 5K 突破率 | 多少比例的视频超过 5K |
| 10K 突破率 | 多少比例的视频超过 10K |
| 100K 爆款率 | 爆款命中率 |
| 早期突破 | 加入后多久出第一个爆款 |
| 视频数 | 累计产出量 |
| 阶段判断 | Early / Mid / Potential Validation |

### 输出
**4 级分级** + 推荐动作：

| 等级 | 推荐动作 |
|------|---------|
| HIGH | 重点培养 |
| MEDIUM | 持续观察 |
| LOW | 警告 + 改进期 |
| DROP RISK | 清退候选 |

### 数据清洗细节
- **Trend / Warmup 视频自动识别与剔除**（关键词匹配）→ 避免被低质量视频拖累评分

### 方法论来源
分阶段评估思路来自自身团队与成熟 UGC 竞品的数据研究和回测。在每个账号发布二十多条内容时，为 Coach 提供判断依据。详见 [D3 模块](../../04-data-analysis-insights/D3-turbo-insights/)。

## 📊 Key Results

- ✅ **评估 600+ 位大使**
- ✅ 支持 Coach 按周或双周评估、指导与人员调整。
- ✅ 评分辅助 Coach 判断，最终培养或终止合作由 Coach 决定。

## 🔧 What I Owned

- **评分模型设计**（多维度权重 + 4 级分级阈值）
- **Python 实现**（数据清洗 + 评分计算 + 报告生成）
- **HTML 报告输出**（Coach 团队直接打开看）
- **与 Coach 清退执行流程对齐**（评分输出 → Coach 团队清退执行 → Creator 池状态更新）

---

[← Board 02](../) · [← Main Portfolio](../../)

## 已收回本项目的详细材料

- [01 · Problem & Context](docs/01-problem-and-context.md)
- [历史研究文档：阶段观察与评分依据（当前口径见确认记录）](docs/02-data-insight.md)
- [03 · Scoring Model · 评分模型详细设计](docs/03-scoring-model.md)
- [04 · Product Integration · 与 Coach 工作流的集成](docs/04-product-integration.md)
- [05 · Results · 量化效果](docs/05-results.md)
- [sample_data.csv](samples/sample_data.csv)
