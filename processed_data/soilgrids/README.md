# SoilGrids 土壤属性数据说明

本目录存放研究区（新郑市）经过裁剪与预处理后的 **SoilGrids 2.0** 土壤理化性质栅格数据，涵盖表层土壤两个深度区间（`0-5cm` 与 `5-15cm`）的 5 项核心指标。

## 文件列表

| 文件名 | 土壤指标 | 深度区间 | 单位 | 文件大小 | 数据格式 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `soilgrids_soc_0-5cm_g_kg.tif` | 土壤有机碳含量（Soil Organic Carbon, SOC） | 0–5 cm | g/kg | 34 KB | GeoTIFF (`.tif`) |
| `soilgrids_soc_5-15cm_g_kg.tif` | 土壤有机碳含量（Soil Organic Carbon, SOC） | 5–15 cm | g/kg | 30.86 KB | GeoTIFF (`.tif`) |
| `soilgrids_phh2o_0-5cm_pH.tif` | 土壤酸碱度（pH in $\text{H}_2\text{O}$） | 0–5 cm | pH | 22.65 KB | GeoTIFF (`.tif`) |
| `soilgrids_phh2o_5-15cm_pH.tif` | 土壤酸碱度（pH in $\text{H}_2\text{O}$） | 5–15 cm | pH | 22.13 KB | GeoTIFF (`.tif`) |
| `soilgrids_nitrogen_0-5cm_g_kg.tif` | 土壤全氮含量（Total Nitrogen） | 0–5 cm | g/kg | 33 KB | GeoTIFF (`.tif`) |
| `soilgrids_nitrogen_5-15cm_g_kg.tif` | 土壤全氮含量（Total Nitrogen） | 5–15 cm | g/kg | 20.69 KB | GeoTIFF (`.tif`) |
| `soilgrids_clay_0-5cm_%.tif` | 黏粒含量（Clay content） | 0–5 cm | %（或质量分数，见下） | 34.86 KB | GeoTIFF (`.tif`) |
| `soilgrids_clay_5-15cm_%.tif` | 黏粒含量（Clay content） | 5–15 cm | %（或质量分数，见下） | 34.75 KB | GeoTIFF (`.tif`) |
| `soilgrids_cec_0-5cm_cmol(c)_kg.tif` | 阳离子交换量（Cation Exchange Capacity, CEC） | 0–5 cm | cmol(c)/kg | 33.73 KB | GeoTIFF (`.tif`) |
| `soilgrids_cec_5-15cm_cmol(c)_kg.tif` | 阳离子交换量（Cation Exchange Capacity, CEC） | 5–15 cm | cmol(c)/kg | 33.28 KB | GeoTIFF (`.tif`) |

## 指标与数值说明

1. **命名规则**：`soilgrids_<指标英文缩写>_<深度区间>_<单位>.tif`，文件名后缀已直接标明对应的物理量纲[span_3](start_span)[span_3](end_span)。
2. **数值缩放提示**：
   - SoilGrids 2.0 原始发布数据通常以整数缩放存储（例如原始 pH 需除以 10，有机碳/全氮原始值需除以 10 或 100）。
   - 本目录文件名已直接标注常规物理单位（如 `g_kg`、`pH`、`%`、`cmol(c)_kg`）[span_4](start_span)[span_4](end_span)，建议在建模前抽查栅格像元值域（例如确认 pH 是否已还原至 `4.0–9.0` 常规区间）以确定是否已做过单位换算。
3. **空间分辨率**：SoilGrids 2.0 全球原始空间分辨率约为 250 m（若已重采样至与其他图层对齐，请以实际栅格元数据的像素大小为准）。

## 数据来源

- **原始数据集**：ISRIC — World Soil Information, SoilGrids 2.0 (Poggio et al., 2021)
- **许可协议**：CC BY 4.0（使用时请按要求注明 ISRIC SoilGrids 数据来源）
