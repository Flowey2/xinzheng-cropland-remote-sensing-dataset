# 新郑市耕地资源质量评价——处理成果数据包

本数据包仅包含已处理的数据成果，不包含原始下载数据。

## 目录
- processed_data/sentinel2：2024、2025年生长季年度去云中位数合成及有效观测次数
- processed_data/dem：约30m Copernicus DEM裁剪成果
- processed_data/worldcover：ESA WorldCover 2021，10m
- processed_data/clcd：CLCD 2020、2022，30m
- processed_data/soilgrids：SoilGrids 2.0，5项属性、两个深度，物理单位版
- processed_data/chirps_v3：2016—2025年月降水精确掩膜栅格及年度裁剪NetCDF
- processed_data/osm：道路、水系、水体矢量
- processed_data/boundary：新郑市行政区边界及投影版本
- processing_records：可用的处理记录和验证清单

## 重要说明
1. Sentinel-2为生长季年度合成，不是逐月影像；输出反射率仍为整数缩放值，使用前需按产品说明处理。
2. SoilGrids为250m模型预测数据，不是实地采样值。十个图层共同零值区域已在修正版中作为缺失处理；该处理依据空间一致性判断，具体缺失原因尚未获得官方确认。
3. CHIRPS约0.05度，为月累计降水数据。
4. OSM为志愿者地图数据，来源和完整性不等同于官方普查数据。
5. CLCD与WorldCover分类体系不同，类别编码不可直接混用。
6. DEM产品为Copernicus GLO-30，实际约30m，不是10m。
7. Sentinel-2数据来源于Copernicus Data Space Ecosystem；使用时应遵循其适用条款并保留来源说明。
8. CLCD采用CC BY 4.0版本数据；OSM数据遵循ODbL并应署名OpenStreetMap contributors。
9. SoilGrids来源为ISRIC SoilGrids 2.0，使用时应保留相应来源及许可说明。
10. 本数据包是数据准备成果，不包含耕地质量综合评分、权重计算或高标准农田选址结论。

具体处理过程可结合 processing_records 和项目聊天记录追溯。
