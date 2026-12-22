# 人类评分 · 评分者说明

本目录提供释字任务的空白评分表 [`human_rating_sheet_blank.csv`](human_rating_sheet_blank.csv)（100 行，已填 `序号 / 字 / 模型训释 / 《说文》原文`）。

## 评分步骤

1. 用表格软件打开 CSV，按列填写：`评分(0-5)`、`评分者编号`（如 R1）、`评分者背景`（如「汉语言文学本科三年级，修过古代汉语」）、`备注`。
2. **盲评**：评分前不要查看模型名称、LLM judge 分数与 `results/`；如可，先打乱行顺序再发。
3. 评分标准（0–5）：见仓库 README「评分标准（0–5）」。

## 采样与一致性

- 最小方案：3 位评分者 × 30 条（同一批锚点）；推荐方案：2 位评分者各评完整 100 条；
- 汇总时报告：每条均分（mean ± SD）、评分者背景与人数、评分者一致性（ICC(2,k) 或二次加权 Cohen's kappa，至少 Pearson / Spearman）、与 LLM judge 的相关。

## 注意

- `results/interpret_rating_sheet.csv` 为已有工作表；如其中已填分数来自 LLM judge，请勿当作人类评分引用。
- 不要把评分表直接提交为最终结果前未经核对；合并后在 `results/leaderboard.md` 单列「人类评分」列并写明人数与一致性。
