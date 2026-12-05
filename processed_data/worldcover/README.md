# WorldCover 地表覆盖数据说明

本目录存放研究区（新郑市）经过裁剪与预处理后的 **ESA WorldCover** 地表覆盖栅格数据。

## 文件列表

| 文件名 | 年份 | 空间分辨率 | 文件大小 | 数据格式 | 说明 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `xinzheng_worldcover_2021_10m.tif`[span_1](start_span)[span_1](end_span) | 2021 | 10 m[span_2](start_span)[span_2](end_span) | 1.24 MB[span_3](start_span)[span_3](end_span) | GeoTIFF (`.tif`)[span_4](start_span)[span_4](end_span) | 新郑市 2021 年 10 米分辨率地表覆盖分类栅格 |

## 类别编码参考（ESA WorldCover v100 / 2021）

ESA WorldCover 原始栅格像元值对应地物类别如下（具体有效类别以实际裁剪区域统计为准）：

- **10**：乔木覆盖（Tree cover）
- **20**：灌木丛（Shrubland）
- **30**：草地（Grassland）
- **40**：耕地（Cropland）
- **50**：建筑/建设用地（Built-up）
- **60**：裸地/稀疏植被（Bare / sparse vegetation）
- **70**：冰雪（Snow and ice）
- **80**：永久性水体（Permanent water bodies）
- **90**：草本湿地（Herbaceous wetland）
- **95**：红树林（Mangroves）
- **100**：苔藓和地衣（Moss and lichen）

## 数据来源

- **原始数据集**：ESA WorldCover 10m 2021 v100（Zanaga et al., 2021）
- **许可协议**：CC BY 4.0（使用时请按要求注明 ESA WorldCover 数据来源）
