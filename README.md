# bungoma-bsi-analysis
Python workflow for calculating, clipping, and visualizing the Bare Soil Index (BSI) for Bungoma County (2014 &amp; 2018) using Rasterio and GeoPandas.
# Bare Soil Index (BSI) Analysis — Bungoma County (2014 & 2018)

A Python remote sensing workflow in Google Colab for mosaicking multispectral satellite bands, computing the **Bare Soil Index (BSI)**, and clipping the outputs to the administrative boundary of **Bungoma County, Kenya** for the years **2014** and **2018**.

## Overview

The Bare Soil Index (BSI) is a normalized spectral index used to map bare soil exposure, agricultural land clearance, and urban expansion by combining Short-Wave Infrared (SWIR), Red, Near-Infrared (NIR), and Blue bands:

$$\text{BSI} = \frac{(\text{SWIR} + \text{Red}) - (\text{NIR} + \text{Blue})}{(\text{SWIR} + \text{Red}) + (\text{NIR} + \text{Blue})}$$

Values range from **-1 to +1**, where higher positive values indicate greater bare soil or built-up surface exposure, and negative values correspond to dense vegetation or water bodies.

## Workflow Summary

1. **Band Mosaicking:** Merges adjacent satellite tiles (`BLUE`, `RED`, `NIR`, `SWIR`) for both 2014 and 2018 using `rasterio.merge`.
2. **BSI Computation:** Calculates pixel-level BSI arrays in `float32` using `NumPy`, handling zero-division and masking background `NoData` pixels (`NaN`).
3. **Boundary Reprojection & Clipping:** Reprojects the Bungoma County shapefile (`BUNGOMA.shp`) to **WGS 84 / UTM Zone 36N (`EPSG:32636`)** using `GeoPandas` and clips the BSI rasters via `rasterio.mask`.
4. **Visualization:** Generates color-mapped spatial plots (`inferno` colormap, scaled from `-1` to `1`) using `Matplotlib`.

## Project Directory Structure

```text
BSI_PROJECT/
├── 2014/
│   ├── BLUE.TIF, BLUE1.TIF ... SWIR.TIF, SWIR1.TIF
│   ├── *_merged.tif
│   ├── BSI_2014.tif
│   └── BSI_2014_clipped.tif
├── 2018/
│   ├── BLUE.TIF, BLUE1.TIF ... SWIR.TIF, SWIR1.TIF
│   ├── *_merged.tif
│   ├── BSI_2018.tif
│   └── BSI_2018_clipped.tif
└── BUNGOMA/
    └── BUNGOMA.shp
