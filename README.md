# Healthcare Accessibility in Metropolitan France

## Overview

This project explores the geographical accessibility of healthcare facilities in metropolitan France through the reuse and integration of several open datasets.

It combines geographical data, healthcare facility locations and municipal population data to estimate the distance between each municipality and its nearest healthcare facility.

The results are presented through an interactive map, allowing users to explore geographical disparities in healthcare accessibility.

## Interactive map

The interactive map is available here:

**[View the interactive map](./index.html)**

The map displays:
- Municipalities coloured according to their distance from the nearest healthcare facility.
- Healthcare facilities represented by geographical markers.
- Information about each municipality, including its population, nearest healthcare facility and estimated distance.
- A chart showing the distribution of municipalities by distance category.


## Data sources

This project combines three open datasets:

### 1. Healthcare facilities – OpenStreetMap

- **Dataset:** [Localisation des hôpitaux dans OpenStreetMap](https://www.data.gouv.fr/datasets/localisation-des-hopitaux-dans-openstreetmap)
- **Producer:** Magellium
- **Content:** Geographical locations and attributes of hospitals in metropolitan France, extracted from OpenStreetMap.
- **Licence:** Open Database Licence (ODbL).
- **Attribution:** © OpenStreetMap contributors, under the ODbL licence.

### 2. Municipal boundaries – IGN

- **Dataset:** [ADMIN EXPRESS COG](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_ADMIN-EXPRESS)
- **Producer:** Institut national de l'information géographique et forestière (IGN).
- **Version used:** ADMIN EXPRESS COG 4.0, GeoParquet, WGS84G, France, 1 January 2026.
- **Content:** Municipal boundaries and INSEE geographical identifiers.
- **Licence:** Licence Ouverte / Open Licence (Etalab), compatible with ODC-BY and CC-BY 2.0.
- **Attribution:** © IGN – Institut national de l'information géographique et forestière.

### 3. Municipal population – INSEE

- **Dataset:** [Population reference data 2023 – Complete download](https://www.insee.fr/fr/statistiques/8680726)
- **Producer:** Institut national de la statistique et des études économiques (INSEE).
- **Content:** Municipal population figures (`PMUN`).
- **Statistical reference date:** 1 January 2023.
- **Publication date:** December 2025.
- **Geographical reference:** Municipal boundaries as of 1 January 2025.
- **Licence:** Licence Ouverte / Open Licence (Etalab).
- **Source:** INSEE, Populations de référence 2023.

### Map basemap attribution

The map uses Esri World Street Map tiles. Map tile attribution is provided directly in the interactive map.

## Methodology

The analysis follows several steps:

1. **Data collection:** Download the three datasets.
2. **Data preparation:** Load and clean the datasets using Python and Pandas/GeoPandas.
3. **Data integration:** Match municipal population data with geographical municipalities using their INSEE codes.
4. **Coordinate transformation:** Convert geographical data to the Lambert-93 projected coordinate system (EPSG:2154).
5. **Distance calculation:** Calculate the straight-line distance between a representative point of each municipality and its nearest healthcare facility.
6. **Classification:** Group municipalities into distance categories.
7. **Visualization:** Generate an interactive map using Folium.

A spatial nearest-neighbour search based on a KD-tree is used to efficiently identify the closest healthcare facility for each municipality.

## Results

The analysis covers:

- **34,746 municipalities** in metropolitan France.
- **2,489 healthcare facilities** identified in the source dataset.
- **62,656,870 inhabitants** represented by municipalities with matched population data.

Main distance indicators:

| Indicator | Result |
|---|---:|
| Mean distance | 10.4 km |
| Median distance | 9.65 km |
| Maximum distance | 40.4 km |

Approximately 93.3% of the analysed municipalities are located less than 20 km from a healthcare facility.

## Limitations

Several limitations should be considered when interpreting the results:

- Distances are calculated as straight-line distances, not road distances or travel times.
- A representative point is used to represent each municipality. It does not necessarily correspond to the town centre or the location of most inhabitants.
- The healthcare facilities included depend on the completeness and accuracy of the OpenStreetMap-derived dataset.
- The dataset includes healthcare facilities more broadly and does not necessarily represent hospitals exclusively.
- Three municipalities could not be matched with an INSEE population value.
- Geographical boundaries are simplified for visualization purposes. This simplification does not affect the calculated distances.

Therefore, the results provide an indicative geographical accessibility measure rather than a complete assessment of healthcare availability.

## Technologies

- Python 3.11
- Pandas
- GeoPandas
- NumPy
- SciPy
- Shapely
- Folium
- Chart.js

## Reproducibility

The analysis scripts were developed in Python.

The main processing steps include data downloading, data loading, distance calculation and interactive map generation.

The interactive HTML map is published in this repository. The Python source code and original datasets can be provided separately.

## Author and academic context

Project developed as part of the course **Data Interoperability and Semantics**, practical work on the reuse of open data.

Topic: **Reuse of open data – Healthcare accessibility in France**.
