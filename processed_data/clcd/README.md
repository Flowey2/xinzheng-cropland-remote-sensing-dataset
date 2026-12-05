# CLCD 中国年度土地覆盖数据说明

本目录存放研究区（新郑市）经过裁剪与预处理的 **CLCD（China Land Cover Dataset）** 30 m 分辨率土地覆盖栅格数据，涵盖 2020 年与 2022 年两个年份[span_1](start_span)[span_1](end_span)。

## 文件列表

| 文件名 | 年份 | 空间分辨率 | 文件大小 | 数据格式 | 说明 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `xinzheng_clcd_2020_30m.tif`[span_2](start_span)[span_2](end_span) | 2020[span_3](start_span)[span_3](end_span) | 30 m[span_4](start_span)[span_4](end_span) | 94.14 KB[span_5](start_span)[span_5](end_span) | GeoTIFF (`.tif`)[span_6](start_span)[span_6](end_span) | 新郑市 2020 年 30 米分辨率 CLCD 土地覆盖分类栅格[span_7](start_span)[span_7](end_span) |
| `xinzheng_clcd_2022_30m.tif`[span_8](start_span)[span_8](end_span) | 2022[span_9](start_span)[span_9](end_span) | 30 m[span_10](start_span)[span_10](end_span) | 95.12 KB[span_11](start_span)[span_11](end_span) | GeoTIFF (`.tif`)[span_12](start_span)[span_12](end_span) | 新郑市 2022 年 30 米分辨率 CLCD 土地覆盖分类栅格[span_13](start_span)[span_13](end_span) |

## 常见类别编码参考（CLCD）

CLCD 经典分类体系通常包含以下地物类型编码（具体有效像元值与编码版本请以实际栅格统计与对应发布版本说明为准）：

- **1**：耕地（Cropland）
- **2**：林地（Forest）
- **3**：灌木（Shrub）
- **4**：草地（Grassland）
- **5**：水体（Water）
- **6**：冰雪（Snow/Ice）
- **7**：裸地（Barren）
- **8**：不透水面/建设用地（Impervious）
- **9**：湿地（Wetland）

## 使用提示

1. **分类栅格重采样**：土地覆盖分类属于离散类别标签，若需重采样对齐至其他分辨率（如 10 m），请务必使用 **最近邻法（Nearest Neighbor）**，避免双线性或三次卷积产生不存在的中间编码值。
2. **多时相对比与耕地分析**：结合 2020 年与 2022 年两期数据[span_14](start_span)[span_14](end_span)，可用于分析耕地转出/转入变化、地类稳定性或与其他数据源（如 WorldCover、Sentinel-2）进行交叉对比。

## 数据来源

- **原始数据集**：CLCD（China Land Cover Dataset，由武汉大学杨杰、黄昕团队发布，Yang & Huang, 2021 等相关研究）
- **使用说明**：仅供科研与学习交流使用，请遵循 CLCD 数据集原始发布与引用规范。
