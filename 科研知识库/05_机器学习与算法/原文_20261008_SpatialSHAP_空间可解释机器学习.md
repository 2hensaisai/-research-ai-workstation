# 【SHAP实战06】Spatial SHAP：把SHAP值映射到空间

- 公众号：3S&ML（原创，作者 xyt556）
- 发布时间：2026-10-08 10:44（江苏）
- 原文链接：https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ==&mid=2650419431&idx=1&sn=87df2fd82e5ceda696cfccd44eeb8b61
- 篇幅：正文 4272 字，31 个小节
- 所属系列：SHAP 实战（01 原理 / 02 XGBoost+SHAP / 03 Beeswarm / 04 Dependence / 05 Interaction / 06 Spatial SHAP）
- 本文件说明：ima 的 URL 导入接口对微信文章不可靠（本批 5 篇中 3 篇残缺），此文件为 WebFetch 抓取全文留档，用于保证检索完整性。
- 抓取日期：2026-12-09　入库日期：2026-12-09

---

# 【SHAP实战06】Spatial SHAP：把SHAP值映射到空间

> 字数 4272，阅读大约需 22 分钟


> **从“解释模型”到“解释空间”：让每一个像元都有自己的 SHAP 值**

在前面的 SHAP 实战系列中，我们已经完成了：

[SHAP 是什么？机器学习模型可解释性从入门到出图：一款桌面工具一条龙搞定](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419107&idx=1&sn=256f9e6bc6a7ed7f3e00fed0c9a4ac4b&scene=21#wechat_redirect)

[【SHAP实战05】SHAP Interaction：探索变量之间的交互作用](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419394&idx=1&sn=b7d8a8638504209f35e86285f169da60&scene=21#wechat_redirect)

[【SHAP实战04】SHAP Dependence：揭示地学变量的非线性关系](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419382&idx=1&sn=0ad00a1daadd12ced15c37989567e9bb&scene=21#wechat_redirect)

[【SHAP实战03】SHAP Beeswarm：如何判断变量影响方向？](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419371&idx=1&sn=5daf9c0664fef70e6c9f0da0299ab6cd&scene=21#wechat_redirect)

[【SHAP实战02】XGBoost + SHAP：从预测模型到可解释机器学习](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419336&idx=1&sn=e1383aac807f6cef8bfc5c9c75f200e3&scene=21#wechat_redirect)

[HAP实战01】-从“黑箱模型”到“可解释模型”：SHAP分析原理与应用](https://mp.weixin.qq.com/s?__biz=MzIyNDIxNzQ5MQ%3D%3D&mid=2650419283&idx=1&sn=315591072cd64873481071b84f6e5f68&scene=21#wechat_redirect)

- • SHAP 基本原理
- • XGBoost + SHAP
- • SHAP Beeswarm
- • SHAP Dependence
- • SHAP Interaction

前面的分析主要回答：

> 哪些变量重要？

> 一个变量如何影响模型？

> 两个变量之间有没有交互作用？

但对于遥感、GIS和地学研究，还有一个更加关键的问题：

> **这种影响发生在哪里？**

例如，我们利用：

```
NDVI
NDBI
DEM
AOD
TEMP
PREC
```

预测：

```
LST
```

普通 SHAP 可以告诉我们：

> NDVI 对模型预测的重要性较高。

但是：

> **NDVI 在徐州哪个区域对 LST 的影响最大？**

> **哪些地方 NDVI 的 SHAP 值为负？**

> **哪些地方 NDBI 对 LST 的正向贡献最强？**

> **不同区域的模型解释结果是否存在明显空间异质性？**

这就需要：

# Spatial SHAP

* * *

# 一、什么是 Spatial SHAP？

Spatial SHAP 可以简单理解为：

> **将机器学习模型产生的 SHAP 值重新赋回原始空间位置，从而得到 SHAP 的空间分布。**

普通 SHAP：

```
样本
 ↓
XGBoost
 ↓
SHAP
 ↓
NDVI = -1.25
NDBI = +2.36
DEM  = +0.48
```

Spatial SHAP：

```
遥感影像
    ↓
像元样本
    ↓
XGBoost
    ↓
SHAP
    ↓
SHAP值
    ↓
重新写入像元位置
    ↓
GeoTIFF
    ↓
GIS空间分布图
```

最终可以得到：

```
NDVI_SHAP.tif
NDBI_SHAP.tif
DEM_SHAP.tif
AOD_SHAP.tif
TEMP_SHAP.tif
PREC_SHAP.tif
```

每一个 GeoTIFF 都代表：

> **该变量对模型预测结果的局部贡献。**

* * *

# 二、为什么 Spatial SHAP 对遥感特别重要？

遥感数据最大的优势之一就是：

> **空间连续性。**

例如：

```
NDVI.tif
NDBI.tif
DEM.tif
LST.tif
```

每一个像元都有一个空间位置。

假设：

```
NDVI_SHAP.tif
```

某个像元的值为：

```
-3.2
```

它表示：

> 在这个空间位置上，NDVI 对模型预测值产生了约 -3.2 个模型输出单位的贡献。

而另一个像元：

```
+2.1
```

表示：

> 在这个位置上，NDVI 对模型预测产生了正向贡献。

于是我们就从：

```
一个总体 SHAP 值
```

变成：

```
每一个空间位置都有一个 SHAP 值
```

* * *

# 三、Spatial SHAP 最核心的公式

普通 SHAP：

对于空间数据，可以把第  个像元表示为：

那么：

其中：

表示：

> 第  个空间位置中，第  个变量对预测结果的 SHAP 贡献。

因此可以得到：

```
              空间位置 i
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
     NDVI         NDBI         DEM
       ↓           ↓           ↓
    φNDVI        φNDBI        φDEM
       ↓           ↓           ↓
       └───────────┼───────────┘
                   ↓
               LST预测
```

最终：

这就是 Spatial SHAP 的理论基础。

* * *

# 四、Spatial SHAP 和普通 SHAP 的区别

可以简单理解：

分析

主要回答

SHAP Bar

哪些变量重要？

SHAP Beeswarm

变量如何影响预测？

SHAP Dependence

非线性关系是什么？

SHAP Interaction

哪些变量共同作用？

**Spatial SHAP****这种影响发生在哪里？**

因此：

```
SHAP
 ↓
解释变量
 ↓
Spatial SHAP
 ↓
解释空间
```

这是地学机器学习非常重要的一步。

* * *

# 五、一个典型的遥感案例

继续使用前面文章中的：

> **多源环境变量 → LST预测**

假设我们拥有：

```
NDVI.tif
NDBI.tif
DEM.tif
AOD.tif
TEMP.tif
PREC.tif
```

目标变量：

```
LST.tif
```

数据结构：

```
         NDVI
           │
         NDBI
           │
          DEM
           │
          AOD
           │
         TEMP
           │
          PREC
           ↓
        XGBoost
           ↓
          LST
```

训练完成以后：

```
XGBoost
   ↓
SHAP
   ↓
每一个像元的 SHAP
   ↓
GeoTIFF
```

* * *

# 六、第一步：准备栅格数据

假设我们已经有：

```
data/
│
├── NDVI.tif
├── NDBI.tif
├── DEM.tif
├── AOD.tif
├── TEMP.tif
├── PREC.tif
└── LST.tif
```

首先读取：

```
import rasterio
import numpy as np
import pandas as pd
```

定义变量：

```
features = [
    "NDVI",
    "NDBI",
    "DEM",
    "AOD",
    "TEMP",
    "PREC"
]
```

* * *

# 七、第二步：读取所有栅格

```
raster_data = {}

with rasterio.open("NDVI.tif") as src:

    profile = src.profile.copy()

    raster_data["NDVI"] = src.read(1)

    height = src.height
    width = src.width

    transform = src.transform
    crs = src.crs


for feature in features[1:]:

    with rasterio.open(f"{feature}.tif") as src:

        raster_data[feature] = src.read(1)
```

这里非常重要：

> 所有栅格必须具有一致的空间参考、分辨率、范围和行列数。

* * *

# 八、第三步：构造像元样本

原来的：

```
二维栅格
```

例如：

```
1000 × 1000
```

需要转换为：

```
1000000 × 6
```

即：

```
每一行 = 一个像元
每一列 = 一个变量
```

代码：

```
X_stack = np.column_stack([
    raster_data[feature].ravel()
    for feature in features
])

X = pd.DataFrame(
    X_stack,
    columns=features
)
```

得到：

```
        NDVI    NDBI    DEM    AOD   TEMP   PREC
0       0.42    0.12   126    0.31   25.2   632
1       0.45    0.15   131    0.29   25.6   645
2       0.38    0.09   118    0.34   24.8   612
...
```

* * *

# 九、第四步：处理 NoData

这是 Spatial SHAP 最容易出问题的地方之一。

例如：

```
NDVI
```

某些像元可能为：

```
-9999
```

而：

```
DEM
```

可能是：

```
0
```

所以不能直接把所有像元送进模型。

建立有效像元掩膜：

```
nodata_mask = np.zeros(len(X), dtype=bool)

for feature in features:

    values = X[feature].values

    nodata_mask |= ~np.isfinite(values)
```

如果数据采用：

```
-9999
```

则：

```
nodata_mask |= X[feature].values == -9999
```

最终：

```
valid_mask = ~nodata_mask
```

只保留有效像元：

```
X_valid = X.loc[valid_mask].copy()
```

* * *

# 十、第五步：利用已经训练好的 XGBoost

假设前面已经训练好了：

```
model
```

建立 SHAP Explainer：

```
import shap

explainer = shap.TreeExplainer(model)
```

然后：

```
shap_values = explainer(X_valid)
```

此时：

```
shap_values.values
```

的结构是：

```
有效像元数 × 变量数
```

例如：

```
850000 × 6
```

也就是：

```
850000个像元
×
6个变量
```

* * *

# 十一、第六步：把 SHAP 值重新恢复成空间结构

这是整个 Spatial SHAP 最关键的一步。

例如：

```
ndvi_shap = np.full(
    len(X),
    np.nan
)

ndvi_shap[valid_mask] = (
    shap_values.values[:, 0]
)
```

然后恢复成二维：

```
ndvi_shap = ndvi_shap.reshape(
    height,
    width
)
```

这样：

```
一维 SHAP
    ↓
二维空间 SHAP
```

就完成了。

* * *

# 十二、第七步：输出 GeoTIFF

```
profile.update(
    dtype="float32",
    count=1,
    nodata=np.nan
)
```

保存：

```
with rasterio.open(
    "NDVI_SHAP.tif",
    "w",
    **profile
) as dst:

    dst.write(
        ndvi_shap.astype("float32"),
        1
    )
```

现在就得到了：

```
NDVI_SHAP.tif
```

可以直接加载到：

- • QGIS
- • ArcGIS Pro
- • ArcMap
- • ENVI

中。

* * *

# 十三、一次性输出所有变量的 SHAP

当然没有必要一个变量一个变量地写。

可以循环：

```
for i, feature in enumerate(features):

    shap_map = np.full(
        len(X),
        np.nan,
        dtype=np.float32
    )

    shap_map[valid_mask] = (
        shap_values.values[:, i]
    )

    shap_map = shap_map.reshape(
        height,
        width
    )

    output_file = f"{feature}_SHAP.tif"

    with rasterio.open(
        output_file,
        "w",
        **profile
    ) as dst:

        dst.write(
            shap_map,
            1
        )

    print(f"已输出：{output_file}")
```

最终得到：

```
SHAP/
│
├── NDVI_SHAP.tif
├── NDBI_SHAP.tif
├── DEM_SHAP.tif
├── AOD_SHAP.tif
├── TEMP_SHAP.tif
└── PREC_SHAP.tif
```

* * *

# 十四、这时候真正有意思的事情来了

打开：

```
NDVI_SHAP.tif
```

你会看到一张地图。

例如：

```
             NDVI SHAP
        ┌─────────────────┐
        │  -2.3  -1.8     │
        │  -1.5  -0.8     │
        │  -0.4   0.2     │
        │   0.8   1.5     │
        └─────────────────┘
```

这意味着：

不同空间位置上：

> **NDVI 对 LST 的模型贡献不同。**

这就是：

# 空间异质性

* * *

# 十五、如何解释 SHAP 空间图？

这是 Spatial SHAP 最关键的科研问题。

假设：

```
NDVI_SHAP
```

某区域：

```
SHAP < 0
```

可以解释为：

> 在该空间位置上，NDVI 对模型预测值产生负向贡献，即将预测结果推向低于模型基准值的方向。

如果：

```
SHAP > 0
```

则：

> NDVI 对模型预测产生正向贡献。

注意：

> **正负代表模型贡献方向，而不是因果关系。**

* * *

# 十六、Spatial SHAP 最重要的图：变量贡献空间分布

可以把：

```
NDVI_SHAP
NDBI_SHAP
DEM_SHAP
AOD_SHAP
```

分别制图。

例如：

```
          LST空间解释
                │
     ┌──────────┼──────────┐
     ↓          ↓          ↓
 NDVI_SHAP   NDBI_SHAP   DEM_SHAP
     ↓          ↓          ↓
 植被贡献    城市贡献    地形贡献
```

这样研究就从：

> “NDVI 是重要变量”

进一步变成：

> “NDVI 对 LST 的影响主要集中在哪些区域？”

* * *

# 十七、Spatial SHAP + GIS

Spatial SHAP 输出的是：

```
GeoTIFF
```

因此可以直接进入 GIS 工作流：

```
Spatial SHAP
      ↓
GeoTIFF
      ↓
QGIS / ArcGIS Pro
      ↓
空间统计
      ↓
热点分析
      ↓
分区统计
      ↓
空间回归
```

例如：

```
NDVI_SHAP.tif
```

可以进一步进行：

- • Jenks Natural Breaks
- • Quantile
- • Equal Interval
- • Zonal Statistics
- • Moran's I
- • Local Moran's I
- • Getis-Ord Gi*
- • 热点分析

* * *

# 十八、Spatial SHAP + 行政区统计

假设研究区包含：

```
云龙区
贾汪区
鼓楼区
泉山区
```

可以对：

```
NDVI_SHAP.tif
```

进行分区统计。

例如：

```
区域       Mean SHAP
云龙区      -1.25
贾汪区      -0.83
鼓楼区      -1.67
泉山区      -1.42
```

这时候就可以研究：

> 不同区域中 NDVI 对 LST 模型预测的贡献是否存在差异。

注意：

这仍然是**模型贡献的空间差异**，不能直接等同于真实生态效应差异。

* * *

# 十九、Spatial SHAP + SHAP Dependence

Spatial SHAP 和前面的 Dependence Plot 可以结合起来。

例如：

```
NDVI
 ↓
SHAP Dependence
 ↓
发现非线性
 ↓
Spatial SHAP
 ↓
判断这种贡献在哪些区域出现
```

形成：

```
        NDVI
          ↓
    非线性响应关系
          ↓
      SHAP值
          ↓
    空间重新映射
          ↓
    NDVI_SHAP.tif
```

这比单纯画一张 SHAP Dependence Plot 更进一步。

* * *

# 二十、Spatial SHAP + Interaction

前一篇我们分析：

```
NDVI × NDBI
```

如果进一步空间化，就可以得到：

```
NDVI_NDBI_Interaction.tif
```

于是可以回答：

> **NDVI 和 NDBI 的模型交互作用主要发生在哪里？**

这就非常接近地学研究真正关心的：

> **空间异质性 + 非线性 + 交互作用**

* * *

# 二十一、完整的空间解释框架

到这里，我们可以形成：

```
                  XGBoost
                     │
                     ↓
                   SHAP
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
    Importance   Dependence    Interaction
       │             │             │
       └─────────────┼─────────────┘
                     ↓
               Spatial SHAP
                     ↓
                 GeoTIFF
                     ↓
              空间分布/异质性
                     ↓
               地学机制分析
```

这已经不是简单的：

> “机器学习 + SHAP”

而是：

> **空间可解释机器学习（Spatial Explainable Machine Learning）**

* * *

# 二十二、一个非常重要的问题：Spatial SHAP 是不是一种新的 SHAP 算法？

严格来说：

> **Spatial SHAP 通常不是指一个完全独立的新 SHAP 数学算法。**

更多时候，它表示：

> **将 SHAP 解释结果与空间位置结合起来进行空间化表达和分析。**

核心步骤仍然是：

```
SHAP
 ↓
每个样本的局部贡献
 ↓
保留样本空间坐标
 ↓
重新映射
 ↓
空间分析
```

因此，在论文中最好明确说明：

> 本研究采用 TreeSHAP 计算局部特征贡献，并将像元级 SHAP 值重新映射至其原始空间位置，以获得变量贡献的空间分布。

这种表述通常比简单写：

> “采用 Spatial SHAP 算法”

更加严谨。

* * *

# 二十三、完整 Spatial SHAP 代码

下面把整个过程整理成一个可以直接修改的版本。

```
import osimport numpy as npimport pandas as pdimport rasterioimport shap# ============================================================# 1. 参数# ============================================================input_dir = "data"output_dir = "SHAP"os.makedirs(output_dir, exist_ok=True)features = [    "NDVI",    "NDBI",    "DEM",    "AOD",    "TEMP",    "PREC"]# ============================================================# 2. 读取第一个栅格，获取空间参考# ============================================================first_file = os.path.join(    input_dir,    f"{features[0]}.tif")with rasterio.open(first_file) as src:    profile = src.profile.copy()    height = src.height    width = src.width    transform = src.transform    crs = src.crs    raster_data = {}    raster_data[features[0]] = src.read(1)# ============================================================# 3. 读取其他变量# ============================================================for feature in features[1:]:    file = os.path.join(        input_dir,        f"{feature}.tif"    )    with rasterio.open(file) as src:        data = src.read(1)        if data.shape != (height, width):            raise ValueError(                f"{feature} 与参考栅格尺寸不一致"            )        raster_data[feature] = data# ============================================================# 4. 构造像元数据表# ============================================================X_stack = np.column_stack([    raster_data[feature].ravel()    for feature in features])X = pd.DataFrame(    X_stack,    columns=features)# ============================================================# 5. 构建有效像元掩膜# ============================================================valid_mask = np.ones(    len(X),    dtype=bool)for feature in features:    values = X[feature].values    valid_mask &= np.isfinite(values)    # 根据实际数据的无效值设定（如 -9999）    valid_mask &= (values != -9999)X_valid = X.loc[valid_mask].copy()print(f"总像元数：{len(X):,}")print(f"有效像元数：{len(X_valid):,}")# ============================================================# 6. SHAP Explainer (确保当前内存中存在 model 变量)# ============================================================explainer = shap.TreeExplainer(model)# ============================================================# 7. 计算 SHAP# ============================================================shap_values = explainer(X_valid)# ============================================================# 8. 输出 Spatial SHAP 栅格# ============================================================profile.update(    driver="GTiff",    count=1,    dtype="float32",    compress="lzw",    nodata=np.nan)for i, feature in enumerate(features):    # 创建完整空间数组    shap_map = np.full(        len(X),        np.nan,        dtype=np.float32    )    # 写入有效像元    shap_map[valid_mask] = shap_values.values[:, i]    # 恢复为二维栅格    shap_map = shap_map.reshape(height, width)    # 保存文件    output_file = os.path.join(        output_dir,        f"{feature}_SHAP.tif"    )    with rasterio.open(output_file, "w", **profile) as dst:        dst.write(shap_map, 1)    print(f"完成：{output_file}")print("Spatial SHAP全部完成！")
```

# 二十四、进一步优化：大区域不能一次性计算

这里有一个实际科研中非常重要的问题。

如果研究区是：

```
10000 × 10000
```

那么像元数：

也就是：

> **1亿个像元。**

如果有：

```
10个变量
```

直接：

```
explainer(X)
```

很容易造成：

- • 内存不足
- • 运行时间过长
- • Python进程崩溃

因此大规模 Spatial SHAP 应采用：

> **分块计算（Chunk / Batch Processing）**

例如：

```
batch_size = 50000

results = []

for start in range(
    0,
    len(X_valid),
    batch_size
):

    end = min(
        start + batch_size,
        len(X_valid)
    )

    X_batch = X_valid.iloc[
        start:end
    ]

    shap_batch = explainer(
        X_batch
    )

    results.append(
        shap_batch.values
    )
```

最后：

```
shap_values_all = np.vstack(
    results
)
```

这样就可以处理更大的遥感数据。

* * *

# 二十五、进一步优化：不要把整幅影像全部转成 DataFrame

对于大规模遥感数据，更推荐：

```
窗口读取
 ↓
窗口计算
 ↓
窗口输出
```

即：

```
GeoTIFF
 ↓
Window
 ↓
XGBoost
 ↓
SHAP
 ↓
SHAP Window
 ↓
GeoTIFF
```

这与普通：

```
read(1)
```

相比，更适合：

- • Landsat区域级分析
- • Sentinel-2大范围分析
- • 全国尺度遥感数据
- • 多年份遥感数据
- • 高分辨率影像

* * *

# 二十六、Spatial SHAP 最终可以得到什么？

假设我们预测：

```
LST
```

最终可以得到：

```
LST_prediction.tif

NDVI_SHAP.tif
NDBI_SHAP.tif
DEM_SHAP.tif
AOD_SHAP.tif
TEMP_SHAP.tif
PREC_SHAP.tif
```

如果进一步计算 Interaction：

```
NDVI_NDBI_Interaction.tif
NDVI_TEMP_Interaction.tif
NDBI_TEMP_Interaction.tif
```

于是整个结果体系变成：

* * *

# 二十七、Spatial SHAP 真正有价值的地方

Spatial SHAP 并不是简单地：

> “给 SHAP 值画一张地图。”

真正有价值的是：

## 从全局解释走向局部空间解释

传统 SHAP：

> NDVI 是重要变量。

Spatial SHAP：

> NDVI 对模型预测的贡献在不同空间位置存在明显差异。

进一步：

> 城市中心、城市边缘、郊区的 NDVI SHAP 分布不同。

再进一步：

> NDVI 与 NDBI 的交互贡献在城市高密度建设区更加明显。

最终：

> **形成具有空间异质性的机器学习解释框架。**

* * *

# 二十八、论文中的结果图可以这样设计

如果做一篇完整的遥感/地学论文，可以设计：

### Figure 1

```
研究区 + 输入变量
```

### Figure 2

```
XGBoost预测结果
```

### Figure 3

```
SHAP Feature Importance
```

### Figure 4

```
SHAP Beeswarm
```

### Figure 5

```
SHAP Dependence
```

### Figure 6

```
SHAP Interaction Heatmap
```

### Figure 7

```
Spatial SHAP
```

例如：

```
┌────────────┬────────────┬────────────┐
│ NDVI SHAP  │ NDBI SHAP  │ DEM SHAP   │
├────────────┼────────────┼────────────┤
│ AOD SHAP   │ TEMP SHAP  │ PREC SHAP  │
└────────────┴────────────┴────────────┘
```

再结合：

```
NDVI × NDBI
```

空间交互图。

这就形成了一套非常完整的：

> **GeoAI + Explainable AI + Spatial Analysis**

研究框架。

* * *

# 二十九、一个需要特别注意的问题

Spatial SHAP 并不意味着：

> **空间上的 SHAP 高值就是变量实际影响强。**

因为 SHAP 值受到：

- • 模型结构
- • 特征分布
- • 训练数据
- • 特征相关性
- • 模型输出尺度

等因素影响。

因此，在论文中建议使用：

> **“模型贡献”**

> **“预测贡献”**

> **“局部解释贡献”**

而不要直接写成：

> “实际生态效应”。

如果要进一步讨论实际机制，应结合：

- • 地学理论
- • 统计模型
- • 空间计量模型
- • 因果推断
- • 实验或观测证据

进行交叉验证。

* * *

# 三十、从 SHAP 到 GeoAI

到这里，我们已经走完了一个非常重要的过程：

```
                Machine Learning
                       ↓
                     SHAP
                       ↓
              ┌────────┼────────┐
              ↓        ↓        ↓
           Importance Dependence Interaction
              │        │        │
              └────────┼────────┘
                       ↓
                  Spatial SHAP
                       ↓
                空间异质性
                       ↓
                 GeoAI解释
```

这也是未来地学机器学习一个非常值得关注的方向：

> **不仅要预测得准，还要知道为什么；不仅要知道为什么，还要知道在哪里。**

* * *

# 三十一、本期总结

Spatial SHAP 的核心并不复杂：

```
训练模型
   ↓
计算SHAP
   ↓
保留空间位置
   ↓
SHAP值重新映射
   ↓
GeoTIFF
   ↓
空间分析
```

但它解决了一个非常关键的问题：

> **SHAP告诉我们“为什么”，Spatial SHAP进一步告诉我们“在哪里”。**

对于遥感和地学研究，可以进一步形成：

```
SHAP
 ↓
变量重要性
 ↓
Dependence
 ↓
非线性
 ↓
Interaction
 ↓
变量协同
 ↓
Spatial SHAP
 ↓
空间异质性
 ↓
GeoSHAP / Spatial XAI
```

这就把传统的：

> **机器学习预测**

推进到了：

> **空间可解释机器学习。**
