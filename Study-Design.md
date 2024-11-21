
Examine two study areas where detailed geologic mapping (at least 1:50,000 resolution) has occurred. The idea is to test out automated and semi-automated methods for lineament detection. 

Research Questions:

* How accurately can lineaments be identified from 1, 10 and 30 meter DEMs in Arizona
* Does Topographic Position Index improve lineament identification.
* What parameters are best in PCI geomatica
* are their ways to improve lineament detection with Deep Learning 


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


