# 文献卡片：Geosci. Model Dev., 17, 5309–5330, 2024

> 深化版（2026-12-08 批量自动提取）。正文提炼自 PDF 全文（96181 字符）；"（文献结论）"为原文内容，"（AI 提炼，待陈博士确认）"为关联分析。本版为自动提取，建议人工复核后再作正式引用。

## 一、基本信息

| 字段 | 内容 |
|---|---|
| 标题 | Geosci. Model Dev., 17, 5309–5330, 2024 |
| 作者 | Sokolowsky（文件名解析） |
| 年份 | 2024 |
| 期刊/会议 | 未提取 |
| DOI | 10.5194/gmd-17-5309-2024 |
| 文献类型 | 期刊论文（待核实） |
| 原文路径 | `F:/陈赛赛工作/预报中心/预报中心方向/天气分型与案例库/开题报告/文献\2024-Sokolowsky- tobac v1.5 introducing fast 3D trancking.pdf` |
| 所属方向 | 方向一：天气系统智能识别与数值化表征 |
| ima 分类 | 03_天气系统智能识别 |
| 入库日期 | 2026-12-08 |
| 核实状态 | 正文已提取；DOI 沿用原卡片记录，未逐条 Crossref 复核 |

## 二、研究问题

- （文献结论，摘要）. There is a continuously increasing need for reliable feature detection and tracking tools based on objective analysis principles for use with meteorological data. Many tools have been developed over the previous 2 decades that attempt to address this need but most have limitations on the type of data they can be used with, feature computational and/or memory expenses that make them unwieldy with larger datasets, or require some form of data reduction prior to use that limits the tool’s utility. The Tracking and Object-Based Analysis of Clouds (tobac) Python package is a modular, open-source tool that improves on the overall generality and utility of past tools. A number of scientific improvements (three spatial dimensions, splits and mergers of features, an internal spectral filtering tool) and procedural enhancements (increased computational efficiency, internal regridding of data, and treatments for periodic boundary conditio

## 三、数据与研究区域

- （文献结论）internally, this tool instead remaps the feature centroids identified by feature detection onto the new grid, allowing segmentation to proceed as normal at the full resolution of the new grid.
- （文献结论）Sokolowsky et al.: tobac v1.5 Grisel et al. 2023) to find the closest point in space to the identified feature location on the new grid.
- （文献结论）Once this is complete, the user can perform segmentation as normal on the new grid.
- （文献结论）One case for the use of the remapping tool is in observational analysis of convection via radar and satellite datasets, which we demonstrate in Fig. 13.
- （文献结论）Features detected from NEXRAD reflectivity data exceeding a 30 dBZ threshold are shown in Fig. 13a.
- （文献结论）These features are then used as markers to segment a GOES-16 satellite-observed brightness temperature dataset, pictured in Fig. 13b.

## 四、方法与关键结果

- （文献结论）internally, this tool instead remaps the feature centroids identified by feature detection onto the new grid, allowing segmentation to proceed as normal at the full resolution of the new grid.
- （文献结论）Sokolowsky et al.: tobac v1.5 Grisel et al. 2023) to find the closest point in space to the identified feature location on the new grid.
- （文献结论）Once this is complete, the user can perform segmentation as normal on the new grid.
- （文献结论）One case for the use of the remapping tool is in observational analysis of convection via radar and satellite datasets, which we demonstrate in Fig. 13.
- （文献结论）Features detected from NEXRAD reflectivity data exceeding a 30 dBZ threshold are shown in Fig. 13a.
- （文献结论）These features are then used as markers to segment a GOES-16 satellite-observed brightness temperature dataset, pictured in Fig. 13b.

## 五、创新点（文献结论）

- （文献结论）There has been a great deal of recent interest in robust, large-scale objective identification and tracking of clouds and other meteorological features (e.g.
- （文献结论）Heus and Seifert, 2013; Hu et al., 2019; Núñez Ocasio et al., 2020).
- （文献结论）As atmospheric phenomena of interest are nearly always in motion due to dynamic and thermodynamic processes, there is substantial utility in tracking frameworks for atmospheric data in general.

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

- （文献结论，摘要）".... There is a continuously increasing need for reliable feature detection and tracking tools based on objective analysis principles for use with meteorological data. Many tools have been developed over the previous 2 decades that attempt to address this need but most have limitations on the type of data they can be used with, feature computational and/or memory expenses that make them unwieldy with larger datasets, or require some form of data reduction prior to use that limits the tool’s util..."

## 九、待验证假设与个人观点

- （AI 推测，待验证）方法与数据能否迁移到本人研究，需小样本验证。

## 十、处理记录

| 日期 | 操作 | 结果 |
|---|---|---|
| 2026-12-08 | PDF 全文提取 + 正文关键内容深化（覆盖骨架卡片） | 成功（自动提取版） |
