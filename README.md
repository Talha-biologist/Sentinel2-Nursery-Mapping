# Monitoring Forest Nurseries with Sentinel-2 Remote Sensing

![R](https://img.shields.io/badge/Language-R-blue?style=for-the-badge&logo=r)
![Sentinel-2](https://img.shields.io/badge/Data-Sentinel--2-success?style=for-the-badge&logo=satellite)
![Status](https://img.shields.io/badge/Status-Completed-orange?style=for-the-badge)

> **Author:** Talha (B.S. Biological Sciences, UVAS Lahore; M.Sc. student, Goethe University Frankfurt)
> **Focus:** remote sensing · GIS · ecological monitoring

## Overview
Forest nurseries supply large-scale afforestation programmes but are hard to monitor manually. This project uses **Sentinel-2 Level-2A** imagery to map and monitor the **Pattoki Forest Nursery** (Punjab, Pakistan): a **Random Forest** classifier separates nursery area from surrounding farmland, and spectral indices track vegetation health and seasonal phenology.

## Objectives
1. **Mapping:** delineate the nursery extent from 10 m Sentinel-2 data.
2. **Health monitoring:** assess vegetation condition with NDVI.
3. **Phenology:** identify peak growth periods (spring and monsoon) from NDVI time series.

## Methods
- **Data:** Sentinel-2 MSI Level-2A from the Copernicus Open Access Hub.
- **Study area:** Pattoki Forest Nursery (31°01′ N, 73°50′ E).
- **Classification:** Random Forest trained on the blue, green, red and NIR bands to classify pixels as *nursery*, *bare soil* or *other vegetation*; training and validation points collected in QGIS.
- **Indices:** NDVI (vegetation density) and NDWI (moisture).
- **Software:** R (`raster`, `sf`, `randomForest`, `ggplot2`) and QGIS.

## Outputs (`maps/`)
- [study_area.png](maps/study_area.png): location of the study site
- [Nursery_Classification_Map.pdf](maps/Nursery_Classification_Map.pdf): supervised classification map of the nursery and surroundings
- [Phenology_NDVI_TimeSeries.tif](maps/Phenology_NDVI_TimeSeries.tif): NDVI time series used for phenology
- [Land_Cover_Statistics.pdf](maps/Land_Cover_Statistics.pdf): area per land-cover class from the Random Forest model

## Repository structure
```
scripts/nursery_mapping.R   full processing and classification workflow
maps/                       output maps, statistics and study-area figure
```

## Usage
A manuscript based on this work has been submitted for publication. The code may be used for learning and review; please contact the author before reusing the maps or ground-truth data.

## Contact
Talha · ta357026@gmail.com
