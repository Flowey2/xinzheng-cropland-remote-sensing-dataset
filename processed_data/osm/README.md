# OpenStreetMap (OSM) 地理要素矢量数据说明

本目录存放研究区（新郑市）经过筛选与裁剪后的 **OpenStreetMap** 矢量要素数据（GeoPackage 格式，`.gpkg`），涵盖水系线要素、水体面要素与道路网要素[span_1](start_span)[span_1](end_span)。

## 文件列表

| 文件名 | 要素类别 | 常见几何类型 | 文件大小 | 数据格式 | 说明 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `osm_waterways.gpkg` | 水系（Waterways） | 线（LineString / MultiLineString） | 118.78 KB[span_2](start_span)[span_2](end_span) | GeoPackage (`.gpkg`)[span_3](start_span)[span_3](end_span) | 河流、渠道、沟渠等线性水系要素 |
| `osm_waterbodies.gpkg` | 水体（Waterbodies） | 面（Polygon / MultiPolygon） | 335.87 KB[span_4](start_span)[span_4](end_span) | GeoPackage (`.gpkg`)[span_5](start_span)[span_5](end_span) | 水库、池塘、湖泊等面状水体要素 |
| `osm_roads.gpkg` | 道路网（Roads） | 线（LineString / MultiLineString） | 1.89 MB[span_6](start_span)[span_6](end_span) | GeoPackage (`.gpkg`)[span_7](start_span)[span_7](end_span) | 高速、国道/省道、县乡道及田间/村级道路等路网要素 |

## 使用提示

1. **格式读取**：`.gpkg` 为开放地理空间联盟（OGC）标准矢量格式，可使用 QGIS、ArcGIS Pro 或 Python（如 `geopandas.read_file()`、`pyogrio`、`fiona`）直接读取，且支持单个 `.gpkg` 文件中包含多个图层（可通过 `fiona.listlayers()` 或 `geopandas.list_layers()` 查看）。
2. **空间分析与耕地关联**：可用于提取道路缓冲区、水系/水体邻近距离、路网密度或地块破碎度等空间特征，使用前建议统一检查坐标系（CRS，如 WGS84 / EPSG:4326 或投影坐标系）与研究区边界对齐。
3. **众包数据完整性**：OSM 数据由社区协作维护，局部乡村道路或小型灌溉沟渠的标签与完整度可能存在差异，建议结合遥感影像或官方底图核验。

## 数据来源

- **原始数据集**：OpenStreetMap（© OpenStreetMap contributors）
- **许可协议**：ODbL（Open Database License，使用时请按要求注明 `© OpenStreetMap contributors`）
