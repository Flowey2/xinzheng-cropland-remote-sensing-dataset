# CHIRPS v3 月度 GeoTIFF 文件说明

本目录存放研究区（新郑市）按月切分/导出的 **CHIRPS v3** 月度降水 GeoTIFF（`.tif`）栅格文件，共 **120 项**（对应 2016–2025 年共 120 个自然月），详细说明见上级目录 [`../README.md`](../README.md)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)。

## 文件命名与示例

所有文件均采用统一命名格式：`chirps_YYYY-MM.tif`（例如 `chirps_2025-12.tif`、`chirps_2025-11.tif`、……、`chirps_2025-02.tif` 等，单个文件约数百字节至数 KB 量级）[span_27](start_span)[span_27](end_span)。

## 使用提示

1. **按月聚合**：可根据文件名中的 `YYYY-MM` 直接按年汇总为年降水量，或按春/夏/秋/冬月份筛选季节降水特征。
2. **文件核查**：部分月度 `.tif` 文件体积很小（如截图所示数百字节量级）[span_28](start_span)[span_28](end_span)，正式参与统计或建模前建议批量遍历检查栅格尺寸、有效像元与 `nodata` 值是否正常。
