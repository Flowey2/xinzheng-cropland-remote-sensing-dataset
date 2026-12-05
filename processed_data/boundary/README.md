# Boundary 研究区边界与兴趣区（AOI）数据说明

本目录存放研究区（新郑市）的边界与兴趣区（Area of Interest, AOI）矢量文件，涵盖 GeoJSON（`.geojson`）与 GeoPackage（`.gpkg`）格式，以及地理坐标系与投影坐标系两个版本[span_1](start_span)[span_1](end_span)。

## 文件列表

| 文件名 | 坐标参考系提示 | 文件大小 | 数据格式 | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| `xinzheng_boundary.geojson`[span_2](start_span)[span_2](end_span) | 地理坐标系（通常为 EPSG:4326） | 2.6 KB[span_3](start_span)[span_3](end_span) | GeoJSON (`.geojson`)[span_4](start_span)[span_4](end_span) | 新郑市行政边界矢量文件 |
| `xinzheng_aoi_4326.geojson`[span_5](start_span)[span_5](end_span) | EPSG:4326（WGS 84 经纬度） | 3.08 KB[span_6](start_span)[span_6](end_span) | GeoJSON (`.geojson`)[span_7](start_span)[span_7](end_span) | EPSG:4326 坐标系下的新郑市研究区 AOI 矢量文件 |
| `xinzheng_aoi_4547.gpkg`[span_8](start_span)[span_8](end_span) | EPSG:4547（CGCS2000 3度带高斯克吕格投影） | 98.3 KB[span_9](start_span)[span_9](end_span) | GeoPackage (`.gpkg`)[span_10](start_span)[span_10](end_span) | EPSG:4547 投影坐标系下的新郑市研究区 AOI 矢量文件 |

## 使用提示

1. **坐标系选择**：
   - `EPSG:4326` 为经纬度地理坐标系，适合跨平台交换、Web 地图展示或与经纬度底图对齐；
   - `EPSG:4547` 为平面投影坐标系（单位通常为米），适合进行面积统计、缓冲区分析、距离量算或空间几何运算。
2. **数据裁剪与掩膜**：可作为统一的空间基准范围，用于对栅格数据（如 WorldCover、Sentinel-2、DEM、SoilGrids、CLCD、CHIRPS）或其他矢量图层进行裁剪、掩膜提取与空间一致性核查。

## 数据来源与说明

- **数据说明**：基于公开行政区划/空间范围整理所得的研究区边界与 AOI 文件，仅供科研与学习交流使用；涉及正式行政界线或法定测绘成果时，请以国家或地方自然资源主管部门发布的标准地图与权威数据为准。
