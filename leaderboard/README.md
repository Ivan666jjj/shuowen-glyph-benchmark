# Leaderboard · 字形表义性 Benchmark

> 所有成绩均使用本仓库 `dataset/` 的公开数据与同一评分流程；欢迎提交你的模型。
> 当前基线汇总见 [`../results/leaderboard.md`](../results/leaderboard.md)。

## 任务与指标

| 任务 | 输入 | 输出 | 主指标 | 报告方式 |
|---|---|---|---|---|
| `form`（造字） | 概念 + 部首表（104 概念 / 468 部首） | 字形（部首组合） | 猜义正确率 | 5 seeds 均值 ± 标准差；同时报告「带提示词优化」设置 |
| `interpret`（释字） | 单字（100 个《说文》原字） | 本义 + 构形理据 | 关键词命中率；人类评分（0–5）；LLM judge 仅作参考 | 关键词命中 + 人类评分；如未做人类评分请标明「LLM judge only」 |
| `learn`（可学性） | 使用示例 / 码表 | 猜义 | 三条件正确率 | 无材料 / 使用示例 / 码表 |
| `metrics`（结构） | 1000 轮码表 | — | RSA / CKA（线性）/ 互信息（初 / 中 / 终）/ 整字表义一致性 | 固定脚本复算 |

## 当前基线（2026-10-19，详见 `results/leaderboard.md`）

| 模型 / 设置 | 任务 | 结果 |
|---|---|---|
| DeepSeek `deepseek-chat`（40 轮 × 5 seeds） | `form` | 0.575 ± 0.053 |
| DeepSeek `deepseek-chat`（1000 轮，提示词优化） | `form` | 0.805 |
| DeepSeek 造 → 千问 `qwen3.8-flash` 猜 | `form` | 0.600 ± 0.025 |
| 千问 `qwen3.8-flash` 造 → DeepSeek 猜 | `form` | 0.635 ± 0.049 |
| DeepSeek 造 → GLM `glm-5.3` 猜 | `form` | 0.500 ± 0.043 |
| DeepSeek `deepseek-chat` | `interpret` | 关键词命中 0.970；LLM judge 3.95/5；人类评分招募中 |
| `qwen3.8-max` judge | `interpret` | 4.40/5（LLM judge，不等于人类评分） |
| 1000 轮码表 | `metrics` | RSA 0.313 / CKA 0.108 / MI 0.62 → 0.58 → 0.42 / 一致性 0.896 |

环境：DeepSeek `deepseek-chat`、千问 `qwen3.8-flash`（judge 用 `qwen3.8-max`）、GLM `glm-5.3`；冻结权重，不训练。

## 如何提交你的模型成绩

**方式 A（推荐）：直接改表开 PR**
1. Fork 本仓库，在 `leaderboard/submissions.csv` 末尾加一行（字段见下）；
2. 在 `leaderboard/evidence/` 放复现材料（脚本、日志、结果 JSON 或论文 / 博客链接）；
3. 开 PR，标题 `leaderboard: <model> <task>`；维护者核对后合入。

**方式 B：开 Issue**
用 issue 标题 `[Leaderboard] <model name>`，正文包含：
- 模型名 / 版本 / 日期 / 访问方式（API 或本地权重）
- 跑了哪些任务、seeds 数、是否用提示词优化（附 prompt 链接）
- 完整结果表（均值 ± 标准差）与可复现命令
- 代码 / 日志 / 论文链接

**`leaderboard/submissions.csv` 字段**
```csv
date,model,org,task,setting,seeds,metric,value,std,human_rated,evidence_url,submitted_by
```

## 提交规则（公平性）

- 只能使用本仓库 `dataset/` 的公开数据；不得在测试集上调参；
- `form` 必须报告 5 seeds 的均值与标准差，并说明是否使用提示词优化（两者分栏列出，不混报）；
- `interpret` 的 LLM judge 分数必须标注 judge 模型与版本，且不能冒充人类评分；人类评分必须写明评分者背景、人数、盲评方式与一致性；
- `metrics` 必须用仓库脚本复算；`learn` 需报告三条件；
- 有利益冲突（作者即模型方）请在 PR 说明；维护者保留要求补复现材料的权利。

## 人类评分（招募中）

评分标准与协议见仓库 `templates/human_rating_sheet_blank.csv` 表头说明；评分 0–5 沿用 README 标准；需 2–3 位汉语言 / 古文字背景评分者盲评（不告知模型身份与 LLM judge 分数），报告评分者背景、人数与一致性（ICC(2,k) 或二次加权 Cohen's kappa，至少 Pearson / Spearman）。详见 [`../templates/README.md`](../templates/README.md)。

## 引用

见 [`CITATION.cff`](../CITATION.cff)。如用到本流程，请引用：

> 严毓焕. 《说文》部首驱动的机器造字：468 部、1000 轮与可学性检验[J]. 数字人文研究（审稿中）.
