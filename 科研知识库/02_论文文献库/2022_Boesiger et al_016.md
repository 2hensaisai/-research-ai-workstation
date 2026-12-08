# 文献卡片：Geosci. Model Dev., 15, 1079–1096, 2022

> 深化版（2026-12-08 批量自动提取）。正文提炼自 PDF 全文（83499 字符）；"（文献结论）"为原文内容，"（AI 提炼，待陈博士确认）"为关联分析。本版为自动提取，建议人工复核后再作正式引用。

## 一、基本信息

| 字段 | 内容 |
|---|---|
| 标题 | Geosci. Model Dev., 15, 1079–1096, 2022 |
| 作者 | Boesiger et al（文件名解析） |
| 年份 | 2022 |
| 期刊/会议 | 未提取 |
| DOI | 10.5194/gmd-15-1079-2022 |
| 文献类型 | 期刊论文（待核实） |
| 原文路径 | `F:/陈赛赛工作/预报中心/预报中心方向/天气分型与案例库/开题报告/文献\2022-Boesiger et al-Geoscientific Model Development 2022.pdf` |
| 所属方向 | 方向一：天气系统智能识别与数值化表征 |
| ima 分类 | 03_天气系统智能识别 |
| 入库日期 | 2026-12-08 |
| 核实状态 | 正文已提取；DOI 沿用原卡片记录，未逐条 Crossref 复核 |

## 二、研究问题

- （文献结论，摘要）. Jet streams are fast three-dimensional coherent air flows that interact with other atmospheric structures such as warm conveyor belts (WCBs) and the tropopause. Individually, these structures have a significant impact on the midlatitude weather evolution, and the impact of their interaction is still a subject of research in the atmospheric sciences. A first step towards a deeper understanding of the meteorological processes is to extract the geometry of jet streams, for which we develop an integration-based feature extraction algorithm. Thus, rather than characterizing jet core line purely as extremal line structure of wind magnitude, our core-line definition includes a regularization to favor jet core lines that align with the wind vector field. Based on the line geometry, proximity-based filtering can automatically detect potential interactions between WCBs and jets, and results of an automatic detection of split and merge even

## 三、数据与研究区域

- （文献结论）Note that we use discrete extremal points, i.e., grid points for which all neighboring grid points have a smaller value, in order to avoid the numerical estimation of derivatives.
- （文献结论）All seed points are sorted in descending order by the wind magnitude; i.e., we begin our further processing with the global maximum.
- （文献结论）From each seed point, the jet core line is traced forward and backward, as explained in the following. 3.2.2 Prediction Assuming that the flow direction is a fair estimate for the jet core-line tangent, the prediction estimates the next point bxi+1 of the jet core line in the direction of the velocity field v¯(x): bxi+1 = xi + h · v¯(xi), (4) with h being the integration step size for which we use the grid spacing.
- （文献结论）In practice, we take a fourth-order Runge–Kutta step instead of an Euler step.
- （文献结论）The velocity v¯(xi) at point xi is trilinearly interpolated from the discrete grid storing the velocity values.
- （文献结论）The flow direction is not only an estimate for the next vertex location; it also serves as regularization to align lines with the wind vector field. 3.2.3 Correction Since bxi+1 might not be precisely on the ridge line of the wind magnitude field, a correction is applied, which moves the point in the plane orthogonal to the flow direction back towards the ridge line: xi+1 =bxi+1 + h ·  ∇s(bxi+1) − v¯(bxi+1)· ∇s(bxi+1) T v¯(bxi+1)  , (5) which is iterated until a maximal number of iterations is reached.

## 四、方法与关键结果

- （文献结论）in three equations: the two equations from Eq. (2) and 0 = 0.
- （文献结论）Since this is a local feature extraction method, the resulting jet cores are often short and have to be heuristically connected.
- （文献结论）Especially in combination with a wind magnitude filter, the lines can decay into pieces if no global ideal threshold exists.
- （文献结论）This problem can be reduced by prior smoothing of the fields, which, however, affects the precise location of the feature.
- （文献结论）Rather than extracting lines locally, we choose an integration-based approach to extract the jet core lines using a predictor–corrector algorithm (Banks and Singer, 1994).
- （文献结论）Our aim is to not only extract core-line segments but also to keep track of the connections between them.

## 五、创新点（文献结论）

- （文献结论）Meteorologists face the challenge of making sense out of highly complex atmospheric data, which are large, threedimensional, and time dependent, and contain multiple fields.
- （文献结论）These data are traditionally examined in 2-D (Rautenhaus et al., 2018), with more modern approaches transitioning towards 3-D (Li et al., 2019; Rautenhaus et al., 2015b).
- （文献结论）This is because the atmospheric circulation contains and is governed by numerous three-dimensional flow features and processes that significantly impact the weather (NielsenGammon, 2001; Harnik et al., 2016).

## 六、局限性与不确定来源（文献结论）

- （原文未设独立局限性章节；相关不确定来源需人工核读讨论部分）

## 七、可借鉴点（与本人研究关联）

| 关联方向 | 可借鉴内容 | 具体用途 |
|---|---|---|
| 方向一（天气系统识别） | 天气系统客观识别/分型方法 | 与天气指纹、500 hPa 槽脊/地面高低压识别对照，检验可迁移性 |
| 方向二（污染特征与驱动） | 污染驱动因子/源解析与模型解释方法 | 作为 O₃/PM₂.₅ 驱动机制与 SHAP 解释的参照方法 |
| 方向三（减排评估/方法） | 可解释 ML 或因果推断框架 | 迁移到供热减排响应与多任务建模，需小样本验证 |

> （以上为 AI 关键词匹配生成的关联建议，待陈博士确认）

## 八、原文关键证据

- （文献结论，摘要）".... Jet streams are fast three-dimensional coherent air flows that interact with other atmospheric structures such as warm conveyor belts (WCBs) and the tropopause. Individually, these structures have a significant impact on the midlatitude weather evolution, and the impact of their interaction is still a subject of research in the atmospheric sciences. A first step towards a deeper understanding of the meteorological processes is to extract the geometry of jet streams, for which we develop an ..."
- （文献结论，结论/讨论）"...Jet streams are three-dimensional meteorological flow features that can interact with other atmospheric structures such as warm conveyor belts and the tropopause...."
- （文献结论，结论/讨论）"...We developed an integration-based feature extraction algorithm that locates the explicit jet stream geometry near the tropopause...."

## 九、待验证假设与个人观点

- （AI 推测，待验证）方法与数据能否迁移到本人研究，需小样本验证。

## 十、处理记录

| 日期 | 操作 | 结果 |
|---|---|---|
| 2026-12-08 | PDF 全文提取 + 正文关键内容深化（覆盖骨架卡片） | 成功（自动提取版） |
