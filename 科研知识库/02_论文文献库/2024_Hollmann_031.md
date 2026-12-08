# 文献卡片：Accurate predictions on small data with a tabular foundation model

> 深化版（2026-12-08 批量自动提取）。正文提炼自 PDF 全文（96155 字符）；"（文献结论）"为原文内容，"（AI 提炼，待陈博士确认）"为关联分析。本版为自动提取，建议人工复核后再作正式引用。

## 一、基本信息

| 字段 | 内容 |
|---|---|
| 标题 | Accurate predictions on small data with a tabular foundation model |
| 作者 | Hollmann（文件名解析） |
| 年份 | 2024 |
| 期刊/会议 | 未提取 |
| DOI | 10.1038/s41586-024-08328-6 |
| 文献类型 | 期刊论文（待核实） |
| 原文路径 | `F:/陈赛赛工作/预报中心/预报中心方向/天气分型与案例库/开题报告/文献\2024-Hollmann-Accurate predictions on small data with a tabular foundation model.pdf` |
| 所属方向 | 方向一：天气系统智能识别与数值化表征 |
| ima 分类 | 03_天气系统智能识别 |
| 入库日期 | 2026-12-08 |
| 核实状态 | 正文已提取；DOI 沿用原卡片记录，未逐条 Crossref 复核 |

## 二、研究问题

- （文献结论，摘要）原文未提取到摘要，待核实

## 三、数据与研究区域

- （文献结论）such as CatBoost require training multiple quantile models at different quantiles and reconstructing the distribution from these predictions.
- （文献结论）Even after tuning CatBoost specifically for this task, it produced substantially worse predictions compared with TabPFN, see Fig. 3b.
- （文献结论）With default settings, CatBoost requires 169.3 s and yields further deteriorated results.
- （文献结论）Qualitatively, we observe that TabPFN is True function TabPFN CatBoost MLP Linear 0.5 0 –0.5 0.5 0 –0.5 0.5 0 –0.5 0.5 0 –0.5 0.5 0 –0.5 –0.5 0 0.5 –0.5 0 0.5 –0.5 0 0.5 –0.5 0 0.5 –0.5 0 0.5 –0.5 0 0.5 sin(x) + x x2 |x| Homoscedastic noise Heteroscedastic Step function noise True function TabPFNCatBoost (quantile) Position on the wall (m) 0.8 0.6 0.4 0.2 0 –0.2 –0.4 –0.6 –0.8 0.5 1.0 0.5 1.0 0.5 1.0 Position on the wall (m) 0.4 0.2 0 –0.2 –0.4 24 24 24 Slit width (mm) Slit separation (μm) Slit separation (μm) Slit separation (μm) Slit width (mm) Slit width (mm) a b Fig. 3 | The behaviour of TabPFN and a set of baselines on simple functions.
- （文献结论）In all plots, we use orange for the ground truth and blue for model predictions. a, Each column represents a different toy function, each having a single feature (along the x-axis) and a target (along the y-axis).
- （文献结论）TabPFN can model a lot of different functions, including noisy functions. b, TabPFN can model distributions over outputs out of the box, which is exemplified by predicting the light intensity pattern in a double-slit experiment after observing the positions of 1,000 photons.

## 四、方法与关键结果

- （文献结论）should not be taken as evidence that TabPFN scales well beyond the 10,000 samples and 500 features considered here.
- （文献结论）Comparison with tuned ensemble methods We compare the performance of TabPFN with AutoGluon 1.0 (ref. 40), which combines various machine learning models, including our baselines, into a stacked ensemble41, tunes their hyperparameters and then generates the final predictions using post hoc ensembling (PHE)42,43.
- （文献结论）It thus represents a different class of methods compared with individual baselines.
- （文献结论）To assess whether TabPFN can also be improved by a tuned ensemble approach, we introduce TabPFN (PHE).
- （文献结论）TabPFN (PHE) automatically combines only TabPFN models with PHE and tunes their hyperparameters using a random portfolio from our search space.
- （文献结论）Figure 5c–d compares the performance of TabPFN, TabPFN (PHE), AutoGluon and CatBoost.

## 五、创新点（文献结论）

- （原文未提取到明确段落，待核实）

## 六、局限性与不确定来源（文献结论）

- （文献结论）The limitations of TabPFN are as follows: (1) the inference speed of TabPFN may be slower than highly optimized approaches such as CatBoost; (2) the memory usage of TabPFN scales linearly with dataset size, which can be prohibitive for very large datasets; and (3) our evaluation focused on datasets with up to 10,000 samples and 500 features; scalability to larger datasets requires further study.
- （文献结论）TabPFN is computationally efficient and can run on consumer hardware for most datasets.
- （文献结论）However, training on a new dataset is recommended to run on a (consumer) GPU as this speeds it up by one to three orders of magnitude.

## 七、可借鉴点（与本人研究关联）

| 关联方向 | 可借鉴内容 | 具体用途 |
|---|---|---|
| 方向一（天气系统识别） | 天气系统客观识别/分型方法 | 与天气指纹、500 hPa 槽脊/地面高低压识别对照，检验可迁移性 |
| 方向三（减排评估/方法） | 可解释 ML 或因果推断框架 | 迁移到供热减排响应与多任务建模，需小样本验证 |

> （以上为 AI 关键词匹配生成的关联建议，待陈博士确认）

## 八、原文关键证据

- （文献结论，结论/讨论）"...TabPFN represents a major change in tabular data modelling, leveraging ICL to autonomously discover a highly efficient algorithm that outperforms traditional human-designed approaches on datasets with up to 10,000 samples and 500 features...."
- （文献结论，结论/讨论）"...This shift towards foundation models trained on synthetic data opens up new possibilities for tabular..."

## 九、待验证假设与个人观点

- （AI 推测，待验证）方法与数据能否迁移到本人研究，需小样本验证。

## 十、处理记录

| 日期 | 操作 | 结果 |
|---|---|---|
| 2026-12-08 | PDF 全文提取 + 正文关键内容深化（覆盖骨架卡片） | 成功（自动提取版） |
