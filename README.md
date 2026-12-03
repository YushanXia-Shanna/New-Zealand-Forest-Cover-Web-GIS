# New Zealand Forest Cover Changes — Interactive Web GIS

![QGIS](https://img.shields.io/badge/QGIS-Spatial_Analysis-green)
![PostGIS](https://img.shields.io/badge/PostGIS-Spatial_Database-blue)
![GeoServer](https://img.shields.io/badge/GeoServer-Web_GIS-orange)
![Leaflet](https://img.shields.io/badge/Leaflet-Interactive_Mapping-brightgreen)
![LCDB](https://img.shields.io/badge/LCDB-Land_Cover_Analysis-success)

## Project Overview

This project explores historical and contemporary forest cover changes across New Zealand through an interactive Web GIS application.

The application integrates national geospatial datasets, temporal land cover analysis, regional forestry statistics and interactive mapping to support the exploration of forest distribution, forest composition and environmental change.

The project combines GIS analysis, spatial data processing, database management, web mapping and data visualisation within a collaborative development environment.

## Project Information

| Category | Details |
|---|---|
| Institution | Massey University |
| Programme | Postgraduate Diploma in Arts (Geospatial Science) |
| Course | 158.740 |
| Year | 2025 |
| Project Type | Collaborative Academic GIS Project |
| Team Size | 3 |
| My Role | GIS, Spatial Analysis and Mapping Lead |
| My Responsibilities | Literature Research, Data Collection, Spatial Data Processing, Data Analysis, All GIS Mapping and Regional Infographics |
| Team Collaboration | Web Application Development by an IT-specialised Teammate |
| Primary Dataset | New Zealand Land Cover Database (LCDB v5.0) |
| Primary GIS Software | QGIS |
| Geographic Coverage | New Zealand |
| Primary Focus | Forest Cover Change and Web GIS |
| Study Period | 1996–2018 |

---

## My Contributions — GIS, Spatial Analysis and Mapping Lead

I was primarily responsible for the research, geospatial data processing, spatial analysis, mapping and data visualisation components of this project.

I independently completed all GIS mapping outputs, regional forestry charts and infographics, as well as the preliminary data analysis and literature research. The interactive web application was developed by a teammate with an IT background, incorporating the geospatial datasets and visual outputs I prepared.

### Research and Project Planning

- Conducted literature reviews and background research on historical forest cover changes in New Zealand.
- Contributed to project conceptualisation, research objectives and methodology development.
- Identified, collected and evaluated relevant national geospatial datasets.
- Conducted preliminary data exploration and analysis.

### Spatial Data Processing and Analysis

- Independently processed and analysed spatial datasets using QGIS.
- Extracted forest-related land cover classes from LCDB v5.0.
- Performed land cover classification, reclassification and attribute-based data processing.
- Prepared consistent forest cover datasets for 1996, 2001, 2008, 2012 and 2018.
- Prepared geospatial datasets for integration into the interactive Web GIS application.

### GIS Mapping and Cartography

- Independently produced all GIS mapping outputs for the project.
- Developed multi-temporal forest cover maps.
- Visualised the spatial distribution of different forest types.
- Applied cartographic principles to communicate forest cover patterns and environmental changes.

### Regional Forestry Analysis and Data Visualisation

- Conducted regional forestry statistical analysis.
- Independently designed and produced all regional forestry charts and infographics.
- Analysed native and exotic forest distribution, plantation species composition and forest age distribution.
- Transformed complex spatial and statistical information into accessible visual outputs.

### Project Collaboration and Communication

- Collaborated with the IT-specialised teammate responsible for web application development.
- Prepared spatial datasets and visual materials for web application integration.
- Contributed to technical report writing and documentation.
- Participated in project presentation and demonstration video production.
- Coordinated project tasks and team communication.

---

## Project Objectives

- Investigate historical forest cover changes across New Zealand.
- Identify spatial and temporal patterns of forest distribution.
- Visualise forest cover across multiple time periods.
- Explore native and exotic forest composition.
- Support regional forestry analysis.
- Develop an accessible and interactive Web GIS platform.
- Communicate environmental information through maps and visualisation.

---

## Technical Stack

The following technologies were used across the collaborative project.

| Technology | Application |
|---|---|
| QGIS | Spatial data processing, classification and mapping |
| PostgreSQL | Database management |
| PostGIS | Spatial database management and spatial queries |
| GeoServer | Geospatial data publishing and web services |
| Martin Vector Tile Server | Vector tile delivery |
| Apache HTTP Server | Web application hosting |
| Leaflet | Interactive web mapping |
| Leaflet VectorGrid | Vector tile visualisation |
| HTML5 | Web application structure |
| JavaScript | Interactive web application functionality |
| GeoJSON | Geospatial data exchange |
| SQL | Database queries |
| CQL | Spatial feature filtering |
| PMTiles | Vector tile storage and delivery |

My primary technical contributions focused on QGIS, spatial data processing, land cover classification, mapping and geospatial visualisation.

Web application programming and server-side implementation were primarily undertaken by the project's IT specialist.

---

## Data Sources

| Dataset | Application |
|---|---|
| Land Cover Database (LCDB v5.0) | Historical land cover and forest classification |
| Land Use and Carbon Analysis System (LUCAS) | Land use information |
| LINZ Geospatial Data | Supporting spatial datasets |
| Stats NZ Regional Boundaries | Regional spatial analysis |
| National Exotic Forest Description (NEFD) | Plantation forestry statistics |
| Canopy | Forestry information and supporting statistics |
| Te Ara — The Encyclopedia of New Zealand | Historical forest cover information |

---

## Temporal Forest Cover Analysis

The project examined forest cover across five historical time periods:

| Year | Dataset |
|---|---|
| 1996 | LCDB Forest Cover |
| 2001 | LCDB Forest Cover |
| 2008 | LCDB Forest Cover |
| 2012 | LCDB Forest Cover |
| 2018 | LCDB Forest Cover |

Forest-related land cover classes were extracted and organised into consistent temporal layers to support comparison and interactive visualisation.

---

## Forest Classification

The project examined major forest-related land cover categories, including:

- Indigenous Forest
- Exotic Forest
- Broadleaved Indigenous Hardwoods
- Mānuka and Kānuka
- Deciduous Hardwoods
- Harvested Forest
- Other relevant forest and regeneration categories

Land cover classification and reclassification supported consistent mapping across different time periods.

---

## GIS Data Processing Workflow

1. Identify and collect national geospatial datasets.
2. Import spatial datasets into QGIS.
3. Review attribute tables and land cover classification codes.
4. Extract relevant forest-related features.
5. Classify and reclassify forest cover categories.
6. Prepare individual forest cover layers for each study year.
7. Organise spatial outputs for web mapping integration.
8. Prepare regional forestry statistics and visualisations.
9. Integrate geospatial outputs into the collaborative Web GIS application.

---

## System Architecture

The collaborative application integrates desktop GIS processing, spatial databases, geospatial web services and interactive web mapping.

```mermaid
flowchart TD
    A[National Geospatial Datasets] --> B[QGIS Data Processing]
    B --> C[Forest Cover Layers]
    C --> D[Vector Tile Preparation]
    C --> E[PostgreSQL and PostGIS]
    D --> F[Martin Vector Tile Server]
    E --> G[GeoServer]
    F --> H[Apache Web Server]
    G --> H
    H --> I[Leaflet Web GIS Application]
    I --> J[Interactive Maps and Regional Information]

---

## Supporting Materials

The full academic project report and original group presentation
video are available upon request for recruitment and professional
assessment purposes.

This repository focuses on my individual contributions to the
group project.
