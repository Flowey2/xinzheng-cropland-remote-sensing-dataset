# CHIRPS v3 降水数据说明

本目录存放研究区（新郑市）经过裁剪与预处理的 **CHIRPS v3** 降水数据，包含 **NetCDF（`.nc`）** 与 **月度 GeoTIFF（`.tif`）** 两种格式[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)。

## 目录结构

- **`netcdf/`**：共 10 项文件，按年份存放的 NetCDF 降水数据（`2016`–`2025` 年）[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)。
- **`monthly_tif/`**：共 120 项文件，按月度存放的 GeoTIFF 降水栅格（命名形如 `chirps_YYYY-MM.tif`，对应 10 年共 120 个月份）[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)。

## 使用提示

1. **单位与时间尺度**：CHIRPS 降水产品通常以毫米（mm）或特定尺度因子表示降水量，建议在计算年降水量、季降水量或干旱/降水距平前先检查变量属性（`units` / `scale_factor`）与像元值域。
2. **空间分辨率与重采样**：CHIRPS 原始空间分辨率相对较粗（常见为 `0.05°` 约 5 km 等网格），若与高分辨率遥感/地形数据叠置，请注意空间分辨率差异与坐标参考系统（CRS）对齐。
3. **文件体量提示**：`monthly_tif/` 下共有 120 个月度文件[span_10](start_span)[span_10](end_span)，若需批量上传或下载，注意单次提交的文件数量与仓库体量控制。

## 数据来源

- **原始数据集**：CHIRPS v3（Climate Hazards Group InfraRed Precipitation with Station data, UCSB CHG）
- **使用说明**：仅供科研与学习交流使用，请遵循 CHIRPS 数据集发布方的使用与引用规范。
