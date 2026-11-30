# Alberta Hunting GIS

A QGIS-based hunting, habitat analysis, and terrain visualization project for Alberta.

This project combines Alberta Vegetation Inventory (AVI), Wildlife Management Units (WMUs), Public Land Use Zones (PLUZ), transportation and access data, satellite imagery, AltaLIS elevation data, and NRCan High Resolution Digital Elevation Models (HRDEM) into a single repository-managed QGIS project.

The objective is to identify and analyze:

- Potential bedding habitat
- Potential feeding habitat
- Browse areas
- Mature conifer security cover
- Movement corridors
- Ridge systems
- Saddles
- Draws
- Benches
- Access opportunities
- Public land hunting opportunities

---

## Status

Current Status: Active Development

Repository Features:

- Relative path configuration
- Portable repository structure
- Alberta AVI integration
- WMU and PLUZ boundaries
- AltaLIS terrain analysis
- NRCan HRDEM terrain analysis
- Habitat suitability workflows

---

# Repository Structure

```text
Alberta-Map
¦
+-- README.md
+-- LICENSE
+-- .gitignore
¦
+-- data
¦   +-- avi
¦   ¦   +-- AlbertaVegetationInventoryCrown.gdb
¦   ¦
¦   +-- boundaries
¦   ¦   +-- AB_PLUZ.geojson
¦   ¦   +-- wildlife WMUs
¦   ¦
¦   +-- dem
¦   ¦   +-- Altalis
¦   ¦   +-- Hinton
¦   ¦   +-- Sangudo
¦   ¦   +-- SlaveLake
¦   ¦   +-- HRDEM
¦   ¦
¦   +-- indexes
¦   +-- observations
¦
+-- docs
+-- project
¦   +-- Alberta Map.qgz
¦
+-- screenshots
+-- styles
```

---

# Software Requirements

- QGIS 3.x
- Windows 10/11
- Internet connection for online map services
- Sufficient disk space for raster data

The project is configured to use relative paths and can be moved without requiring datasource repairs provided the repository structure remains intact.

---

# Getting started
## Required Local Datasets

The following datasets are not stored in GitHub because of size constraints.

Required datasets:

- AlbertaVegetationInventoryCrown.gdb
- 25m_Raster.gdb
- AB_PLUZ.geojson
- wildlife WMUs

After cloning the repository, place these datasets into:

data/
+-- avi/
+-- boundaries/
+-- dem/


## Data Storage

Large GIS datasets are not stored in GitHub.

Authoritative data is stored in OneDrive:

- AlbertaVegetationInventoryCrown.gdb
- 25m_Raster.gdb
- AB_PLUZ.geojson
- wildlife WMUs
- HRDEM source datasets

After cloning the repository:

1. Download or sync the GIS data from OneDrive.
2. Place data into the expected directory structure.
3. Open `project/Alberta Map.qgz`.

If relative paths are preserved, the project should load without datasource repair.


## Repository Contents

Large GIS datasets are intentionally excluded from this repository to keep Git history manageable.

The repository contains:

- QGIS project configuration
- Documentation
- Layer definitions
- Symbology
- Processing workflows

The repository does not contain:

- AVI source geodatabases
- AltaLIS DEM datasets
- HRDEM DTM tiles
- Generated hillshades
- Generated contour products

These datasets must be downloaded separately and placed in the expected folder structure.


# Data Sources

## Alberta Vegetation Inventory (AVI)

Dataset:

```text
AlbertaVegetationInventoryCrown.gdb
```

Purpose:

- Forest species identification
- Height classification
- Browse habitat analysis
- Mature bedding cover identification
- Harvest activity review

Key layers:

```text
AVI_Crown
AVI_CrownIndex
AVI_PostInventoryHarvest
AVI_PostInventoryHarvestIndex
```

---

## Wildlife Management Units (WMUs)

Purpose:

- Regulatory hunting unit boundaries
- Trip planning
- Hunt area organization

Layer:

```text
Alberta WMUs
```

Key attributes:

```text
WMUNIT_CODE
WMUNIT_NAME
```

---

## Public Land Use Zones (PLUZ)

Dataset:

```text
AB_PLUZ.geojson
```

Purpose:

- Public access identification
- Hunting access planning
- Public land boundary reference

Attributes include:

```text
PLUZ_NAME
PLUZ_CODE
```

---

## AltaLIS Provincial DEM

Dataset:

```text
25m_Raster.gdb
```

Resolution:

```text
25 metres
```

Purpose:

- Province-wide terrain analysis
- Ridge identification
- Watershed analysis
- Drainage identification
- Saddle identification
- Regional scouting

---

## NRCan High Resolution DEM (HRDEM)

Resolution:

```text
1 metre DTM
```

Coverage Areas:

```text
Hinton
Sangudo
Slave Lake
```

Purpose:

- Detailed terrain analysis
- Bench detection
- Saddle identification
- Draw analysis
- Fine-scale movement corridor analysis

---

# Habitat Layers

## Browse Areas

Purpose:

Identify likely feeding habitat and early successional vegetation.

Filter:

```sql
"SP1" IN ('Aw','Pb')
AND "HEIGHT" < 10
```

Species:

| Code | Species |
|--------|--------|
| Aw | Aspen |
| Pb | Balsam Poplar |

---

## Dense Mature Conifer Bedding Cover

Purpose:

Identify secure bedding areas and thermal cover.

Filter:

```sql
"SP1" IN ('Sw','Sb','Pl','Fb')
AND "HEIGHT" >= 20
AND "DENSITY" = 'A'
```

Species:

| Code | Species |
|--------|--------|
| Sw | White Spruce |
| Sb | Black Spruce |
| Pl | Lodgepole Pine |
| Fb | Balsam Fir |

---

## Secondary Bedding Cover

Purpose:

Identify additional mature conifer cover with moderate density.

Filter:

```sql
"SP1" IN ('Sw','Sb','Pl','Fb')
AND "HEIGHT" >= 20
AND "DENSITY" IN ('A','B')
```

---

# Terrain Processing Workflow

## HRDEM Processing

### Step 1

Download DTM tiles.

Only DTM rasters are required:

```text
dtm_*.tif
```

Ignore generated products such as:

```text
aspect
slope
hillshade
```

---

### Step 2

Build Virtual Raster

QGIS:

```text
Raster
? Miscellaneous
? Build Virtual Raster
```

Output:

```text
*_HRDEM.vrt
```

---

### Step 3

Generate Hillshade

QGIS:

```text
Raster
? Analysis
? Hillshade
```

Settings:

```text
Azimuth = 315
Altitude = 45
Multidirectional Shading = Enabled
```

Outputs:

```text
Hinton_HRDEM_Hillshade.tif
Sangudo_HRDEM_Hillshade.tif
SlaveLake_HRDEM_Hillshade.tif
```

---

### Step 4

Generate Contours

QGIS:

```text
Raster
? Extraction
? Contour
```

Interval:

```text
2 metres
```

Outputs:

```text
Hinton_HRDEM_Contours_2m.gpkg
Sangudo_HRDEM_Contours_2m.gpkg
SlaveLake_HRDEM_Contours_2m.gpkg
```

---

# AltaLIS Terrain Products

## Hillshade

Input:

```text
25m_Raster
```

Settings:

```text
Azimuth = 315
Altitude = 45
Multidirectional Shading = Enabled
```

Output:

```text
Altalis_Hillshade.tif
```

---

## 10m Contours

Input:

```text
25m_Raster
```

Interval:

```text
10 metres
```

Output:

```text
Altalis_Contours_10m.gpkg
```

Purpose:

- Local terrain analysis
- Intermediate terrain visualization

---

## 50m Contours

Input:

```text
25m_Raster
```

Interval:

```text
50 metres
```

Output:

```text
Altalis_Contours_50m.gpkg
```

Purpose:

- Regional scouting
- Major ridge identification
- Watershed analysis
- Access planning

---

# Layer Organization

## Terrain Analysis

```text
Altalis
Hinton
Sangudo
SlaveLake
```

---

## Habitat Analysis

```text
Species
Height
Browse Areas
Dense Mature Conifer Bedding Cover
Secondary Bedding Cover
Post Inventory Harvest
```

---

## Access

```text
Roads
Cutlines
```

---

## Boundaries

```text
WMUs
PLUZ
Parks
Protected Areas
```

---

## Basemaps

```text
Esri World Imagery
OpenStreetMap
World Hillshade
```

---

# How To Use

## Regional Scouting

Enable:

```text
Altalis_Hillshade
Altalis_Contours_50m
WMUs
Roads
Cutlines
```

Use for:

- Regional hunt selection
- Access planning
- Major terrain analysis
- Ridge identification
- Drainage analysis

---

## Habitat Analysis

Enable:

```text
Browse Areas
Dense Mature Conifer Bedding Cover
Roads
Cutlines
```

Interpretation:

### Browse Areas

Generally indicate:

- Feeding habitat
- Regeneration
- Disturbance recovery
- Early successional vegetation

### Dense Mature Conifer Bedding Cover

Generally indicate:

- Security cover
- Thermal cover
- Daytime bedding habitat

---

## Detailed Terrain Analysis

Enable:

```text
HRDEM Hillshade
HRDEM Contours
Browse Areas
Dense Mature Conifer Bedding Cover
```

Use to locate:

- Benches
- Saddles
- Draws
- Terrain funnels
- Travel corridors

---

# Recommended Hunting Analysis Workflow

1. Select target WMU.
2. Confirm public access opportunities.
3. Review roads and cutlines.
4. Identify browse habitat.
5. Identify mature bedding cover.
6. Analyze terrain using hillshade and contours.
7. Identify likely movement routes.
8. Validate using imagery.
9. Verify on the ground.
10. Record observations for future seasons.

---

# Repository Recovery Notes

The project has been configured to use relative paths.

Expected source datasets:

```text
data/avi/AlbertaVegetationInventoryCrown.gdb

data/boundaries/AB_PLUZ.geojson

data/boundaries/wildlife WMUs

data/dem/Altalis/25m_Raster.gdb
```

If layers appear missing:

1. Verify source datasets exist.
2. Confirm relative paths remain enabled.
3. Use "Repair Data Source" if necessary.
4. Save the project after repairs.

---

# Notes

This project is intended as a scouting and habitat analysis tool.

All habitat assessments, terrain interpretations, and movement corridor predictions should be validated with imagery review and field observations before hunting decisions are made.

The repository is designed to be portable, reproducible, and version controlled.