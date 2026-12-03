# New Zealand Forest Cover Changes — Interactive Web GIS

![GIS](https://img.shields.io/badge/GIS-Spatial%20Analysis-green)
![PostGIS](https://img.shields.io/badge/Database-PostgreSQL%20%2F%20PostGIS-blue)
![GeoServer](https://img.shields.io/badge/Server-GeoServer-orange)
![Leaflet](https://img.shields.io/badge/Web%20Mapping-Leaflet-brightgreen)
![JavaScript](https://img.shields.io/badge/Language-JavaScript-yellow)
![QGIS](https://img.shields.io/badge/Software-QGIS-green)

## Project Overview

An interactive Web GIS application developed to investigate
the spatial distribution and temporal changes of forest cover
across New Zealand.

The application integrates national land cover datasets,
spatial databases, vector tile services and interactive web
mapping technologies to support the exploration of native
forests, exotic plantation forests and regenerating vegetation.

The project demonstrates how complex geospatial datasets
can be transformed into accessible and interactive information
for environmental monitoring, land management and
spatial decision-making.

## Project Information

| Category | Details |
|---|---|
| Study Area | New Zealand |
| Analysis Period | 1996–2018 |
| Institution | Massey University |
| Course | 158.740 Location Systems: Spatial Databases, Tools and Applications |
| Year | 2025 |
| Project Type | Postgraduate Academic Group Project |
| Team Size | 3 |

## Project Objectives

- Visualise the spatial distribution of New Zealand's forests.
- Identify forest cover loss and gain over time.
- Differentiate native, exotic and regenerating forest types.
- Integrate land cover and land use information.
- Provide interactive spatial queries and regional summaries.
- Improve the accessibility of complex environmental datasets.
- Develop an efficient web-based geospatial application.

## Technical Stack

| Technology | Application |
|---|---|
| QGIS | Spatial data preparation and analysis |
| PostgreSQL | Database management |
| PostGIS | Spatial data storage and querying |
| GeoServer | Geospatial data services and WFS |
| Martin Vector Tile Server | Efficient vector tile delivery |
| Apache 2.4 | Web server and reverse proxy |
| Leaflet | Interactive web mapping |
| Leaflet VectorGrid | Vector tile rendering |
| HTML5 | Web interface development |
| JavaScript | Interactive map functionality |
| GeoJSON | Spatial data exchange |
| SQL | Database queries |
| CQL | Spatial feature filtering |

## Data Sources

| Dataset | Purpose |
|---|---|
| LCDB v5.0 | Forest classification and temporal land cover analysis |
| LUCAS New Zealand Land Use Map | Detailed land use information |
| LINZ NZ Native Polygons | Native forest distribution |
| LINZ NZ Exotic Polygons | Exotic forest distribution |
| Stats NZ Regional Boundaries | Regional spatial analysis |
| Te Uru Rākau — Canopy | Regional forestry statistics |
| National Exotic Forest Description | Forestry characteristics and statistics |
| Te Ara Historical Maps | Historical forest cover context |

## System Architecture

```mermaid
flowchart TD
    A[National Geospatial Datasets] --> B[QGIS Data Preparation]
    B --> C[PostgreSQL / PostGIS]
    B --> D[Vector Tile Preprocessing]
    C --> E[GeoServer]
    D --> F[Martin Vector Tile Server]
    E --> G[Apache Web Server]
    F --> G
    G --> H[Leaflet Web Application]
    H --> I[Interactive Forest Cover Maps]
    H --> J[Spatial Queries and Regional Information]
