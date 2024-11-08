## [Alanso-Contes 2011](https://digitalcommons.mtu.edu/etds/309) _**Lineament mapping for groundwater exploration using remotely sensed imagery in karst terrain: Rio Tanama and Rio de Arecibo basins in the northern karst of of Puerto Rico**_ 

**Bruining et al., 2011** and **Ramali et al., 2009** suggests geophysical surveys to compliment satellite remote sensing 

"Very-low frequency 3kHz to 30kHz electromagnetic (VLF-EM) surveys have been used for hydrogeologic studies" [!Guerin, 2005]()

"Limestone porosity is increased from dissolution by water moving through joints and bedding planes, eventually creating conduits and caves." 

"Karst topography is mostly characterized by sinkholes. Caves are also common in karst topography and develop due to higher groundwater flow and depend on structure and recharge/discharge points. Geographic location of these features may often seem arbitrary but upon broader perspective can be found to originate and grow along joint strikes or bedding planes [!Easterbrook, 1999]()

"mapping faults, lineaments and discontinuities that can be associated with caver/fissure conduits and mapping faults that can be associated with zones of high permeability and concentrated groundwater flow...Thermal imagery can show sharp temperature contrasts, which could be due to the presence of groundwater discharge through major faults or groundwater presence and ET" [!Meijerink et al., 2007]() 

[!Koike et al., 1995]() used a segment tracing algorithm (STA) 

[!Lee and Moon, 2002]() used Hough transform algorithm. Satellite imagery needs to be pre-processed with a linear edge enhancement method and then converted in to binary format prior to the use of this algorithm

[!Vassilas et al., 2002]() used a modified Hough transform to automatically extract lineaments on a binary image from Landsat TM. Automated method was better on straight features than curvilinear lineaments. 

[!Kocal et al., 2004]() used the LINE module of PCI geomatica for automatic lineament extraction. 

[!Wladis, 1999]() used a second vertical derivative filter to automatically extract lineaments of a DEM

"Choosing the algorithm or filtering threshold and parameter values may also prove to be subjective [!Wladis, 1999]()"

"The important features to look for are: Alighment of hills and valleys and river segments, topography, abrupt elevation changes, drinage patterns, geologic contacts [!Della seta et al., 2004]()

"Geophysical techniques have been used for fracture networks affecting groundwater studies (Rios-Sanchez et al., in Prep)"

[!Djeddi et al. 1998]() used Fraser filtering of VLF-EM data to characterize dimensions of subsurface structures to determine depths and extent of fracture zones. 

## Processing by Dataset

### LiDAR DEM (2m)

* Mosaic
* Hillshade 90 Azimuth
* Hillshade 135 Azimuth
* Hillshade 180 Azimuth
* Hillshade 225 Azimuth
* Hillshade 275 Azimuth
* Hillshade 315 Azimuth (+ 2nd interpreter)

### NED DEM (30m)

* Mosaic
* Hillshade 90 Azimuth
* Hillshade 135 Azimuth
* Hillshade 180 Azimuth
* Hillshade 225 Azimuth
* Hillshade 275 Azimuth
* Hillshade 315 Azimuth 

## Things to Learn About

* Coincidence Analysis 

## Glossary 

**DIP** = Digital image processing techniques 

**NDMI** = Normalized Difference Moisture Index
> can be used to detect moisture changes attributed to lineaments influencing the shallow hydrology in the karst

$NDMI = \frac{B4 - B5}{B4 + B5}$ or $\frac{IR - SWIR}{IR - SWIR}$


# [Villata Echeverria et al., 2022](https://www.mdpi.com/2072-4292/14/21/5400)

RADI - Radius of filtering pixels

> represents the smallest level of detail that will be detected in the input image. With this parameter, we establish the minimum length at which linearities will be detected. The value assigned to this parameter depends significantly on the image resolution and the working scale.  

GTHR - Threshold for edge gradient in pixels

LTHR - threshold for curve length in pixels

> GTHR and LTHR influence the number and length of the lines. The GTHR parameter is responsible for edge detection by thresholding the image [46]. This threshold value represents the minimum value (in terms of color) at which changes between two levels or a grayscale with high contrast will be recognized. This value should be in the range of 0 to 255.

FTHR - threshold for line--fitting error in pixels

ATHR - threshold for angular difference in degrees

DTHR - the threshold for linking distance in pixels


