# DEM 数字高程模型数据说明

本目录存放研究区（新郑市）经过裁剪、空值修复（NoData Fix）与预处理的 **30 m 分辨率数字高程模型（Digital Elevation Model, DEM）** 栅格数据[span_2](start_span)[span_2](end_span)。

## 文件列表

| 文件名 | 空间分辨率 | 文件大小 | 数据格式 | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| `xinzheng_dem_30m_nodatafix.tif`[span_3](start_span)[span_3](end_span) | 30 m[span_4](start_span)[span_4](end_span) | 3.84 MB[span_5](start_span)[span_5](end_span) | GeoTIFF (`.tif`)[span_6](start_span)[span_6](end_span) | 新郑市 30 米分辨率、已完成 NoData 修复的数字高程栅格[span_7](start_span)[span_7](end_span) |

## 使用提示

1. **高程与地形衍生因子**：栅格像元值表示对应位置的高程（通常单位为米，具体以元数据与实际值域为准），可用于提取坡度（Slope）、坡向（Aspect）、地形起伏度、山体阴影（Hillshade）或水文分析因子。
2. **NoData 处理说明**：文件名中的 `nodatafix` 表示已对原始空缺像元进行了填补或修复[span_8](start_span)[span_8](end_span)，但建议在计算坡度/水文流向或与其他图层叠置前，仍用 GDAL / `rasterio` / QGIS 检查一遍 `nodata` 标记与极值范围。
3. **重采样与对齐**：若需与 10 m 影像（如 Sentinel-2、WorldCover）共同建模，建议使用双线性插值或三次卷积重采样对齐至目标网格。

## 数据来源

- **数据源**：常见公开 30 m 全球/区域 DEM 产品（如 SRTM / NASADEM / FABDEM / ASTER GDEM 等，具体原始底图以处理脚本或元数据记录为准）。
- **使用说明**：仅供科研与学习交流使用，请遵循对应原始 DEM 产品的许可与引用规范。
