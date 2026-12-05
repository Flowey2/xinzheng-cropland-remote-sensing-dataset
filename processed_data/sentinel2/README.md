# Sentinel-2 多光谱中值合成数据说明

本目录存放研究区（新郑市）2024 年与 2025 年经过去云、裁剪与年度中值合成（Median Composite）的 **Sentinel-2** 多光谱遥感栅格数据及有效观测次数质量图层。

## 目录结构

- **`2024/`**：2024 年度 Sentinel-2 多光谱中值合成影像及有效观测次数栅格（共 8 个 `.tif` 文件）。
- **`2025/`**：2025 年度 Sentinel-2 多光谱中值合成影像及有效观测次数栅格（共 8 个 `.tif` 文件）。

## 波段与图层说明

每年均包含 6 个常用植被/耕地识别光谱波段（10 m 与 20 m 分辨率）以及 2 个质控计数图层：

| 文件命名模式 | 波段 / 图层名称 | 中心波长 / 含义 | 空间分辨率 | 合成方式 / 单位 |
| :--- | :--- | :---: | :---: | :---: |
| `<YEAR>_B02_10m_median.tif` | Band 2 — 蓝光（Blue） | ~490 nm | 10 m | 年度中值合成（Median） |
| `<YEAR>_B03_10m_median.tif` | Band 3 — 绿光（Green） | ~560 nm | 10 m | 年度中值合成（Median） |
| `<YEAR>_B04_10m_median.tif` | Band 4 — 红光（Red） | ~665 nm | 10 m | 年度中值合成（Median） |
| `<YEAR>_B08_10m_median.tif` | Band 8 — 近红外（NIR） | ~842 nm | 10 m | 年度中值合成（Median） |
| `<YEAR>_B11_20m_median.tif` | Band 11 — 短波红外 1（SWIR 1） | ~1610 nm | 20 m | 年度中值合成（Median） |
| `<YEAR>_B12_20m_median.tif` | Band 12 — 短波红外 2（SWIR 2） | ~2190 nm | 20 m | 年度中值合成（Median） |
| `valid_observations_10m.tif` | 10 m 有效观测次数 | 去云后参与中值合成的有效像元观测次数 | 10 m | 像元计数（次） |
| `valid_observations_20m.tif` | 20 m 有效观测次数 | 去云后参与中值合成的有效像元观测次数 | 20 m | 像元计数（次） |

## 使用提示

1. **分辨率对齐**：`B02`、`B03`、`B04`、`B08` 为 10 m 分辨率，`B11`、`B12` 为 20 m 分辨率[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)。计算 NDWI、LSWI、NDBI 等需跨分辨率组合波段的指数时，请先将 20 m 波段重采样至 10 m 网格。
2. **数据质量筛选**：建议结合 `valid_observations_10m.tif` 与 `valid_observations_20m.tif` 检查边缘或长期多云区域的有效观测次数，过滤无效值（NoData）或低观测次数像元[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)。
3. **反射率缩放**：若原始数据来自 Sentinel-2 L2A 地表反射率产品，常见存储格式为放大 $10000$ 倍的整型（或已转换为 `0–1` 浮点型），使用前请抽查像元值域。

## 数据来源

- **原始数据集**：Copernicus Sentinel-2 MSI（ESA）
- **许可协议**：遵循 Copernicus Sentinel 数据开放获取条款（CC BY-SA 3.0 IGO / 免费开放使用，请注明 Modified Copernicus Sentinel data）
