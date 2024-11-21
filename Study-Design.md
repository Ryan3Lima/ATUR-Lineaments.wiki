
Examine two study areas where detailed geologic mapping (at least 1:50,000 resolution) has occurred. The idea is to test out automated and semi-automated methods for lineament detection. 

Research Questions:

1.  How accurately can lineaments be identified from 1, 10 and 30 meter DEMs in Arizona

2.  Does Topographic Position Index improve lineament identification.

3. What parameters are best in PCI geomatica

4. Are their ways to improve lineament detection with Deep Learning 


* Flowline [len, orientation, startX, startY, endX, endY, centralX, centralY]
* Fault [len, orientation, startX, startY, endX, endY, centralX, centralY]
* Contact [len, orientation, startX, startY, endX, endY, centralX, centralY]
* Roads [len, orientation, startX, startY, endX, endY, centralX, centralY]

LMSA - Lake Mary Study Area

* LMD1 NED_1m
* LMD10 NED_10m
* LMD30 NED_30m
* LMDS30 SRTM_30m



SCSA - Sycamore Canyon Study Area 

* SCD10 NED_10m
* SCD30 NED_30m
* SCDS30  SRTM_30m



Workflow testing: 
1. Low Pass filter or Not
2. Fill DEM or not
3. TPI vs Hillshade
4. PCI vs ArcGIS Deep Learning vs other method


Tools:

TPI tool 1m
TPI tool 10m
TPI tool 30m


Organization:

ArcGIS Project: ATUR-Lineaments-NAZ

Geodatabases: 
* ATUR-Lineaments-NAZ
* SCSA_scratch
* SCSA_out
* LMSA_scratch
* LMSA_out

Folders:

ATUR-Lineaments-NAZ

SCSA_10m
--|Tiles
--|Mosaic
--|TPI
--|PCI

SCSA_30m
--|Mosaic
--|TPI
--|PCI

LMSA_30m
--|Mosaic
--|TPI
--|PCI

LMSA_10m
--|Tiles
--|Mosaic
--|TPI
--|PCI

LMSA_1m
--|SCSA1m_tiles_list.csv
--|Tiles
--|Mosaic
--|TPI
--|PCI
