
# At-Grade Highway–Rail Crossing Safety and Network Dashboard

**Location:** Jefferson County, Alabama  
**Version:** 1.0

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize at-grade highway–rail crossing locations, incident history, fatalities, injuries, traffic volumes, and supporting transportation network datasets for Jefferson County, Alabama.

The dashboard is intended to support transportation safety analysis, infrastructure planning, and accessibility studies. The package includes the interactive dashboard along with processed datasets used for visualization and analysis.


## Project Attribution

This dashboard and associated datasets were developed as part of the **B-Open Project**, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB). The work was developed by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.


## Contents

```
index.html              Main interactive dashboard
data/                   Spatial data files used by the dashboard
dataset/                Processed datasets and downloadable data products
css/                    Stylesheets
js/                     JavaScript files
legend/                 Map legend resources
webfonts/               Font resources used by the dashboard
documentation/          Detailed methodology, workflow, and dataset documentation
README.md               This file
```

## Opening the Dashboard

Open the file:

```
index.html
```

using a modern web browser such as:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox

If the dashboard does not display correctly due to browser security restrictions, serve the folder using a local web server (for example, VS Code Live Server).


## Dashboard Layers

The dashboard includes the following datasets and map layers:

- At-Grade Highway–Rail Crossings
- Highway–Rail Crossing Incident Summary
- Road Network
- Functional Road Classification
- North American Rail Network
- County Boundaries


## Data Sources

The dashboard was developed using publicly available datasets from the following sources:

- Federal Railroad Administration (FRA) – Highway-Rail Grade Crossing Incident Data (Form 57)
- Federal Railroad Administration (FRA) – Highway-Rail Crossing Inventory
- North American Rail Network (NTAD/BTS)
- City of Birmingham GIS Mapping Files
- Overpass Turbo (OpenStreetMap)
- TIGER/US Census Boundary Data

Complete source information, metadata, methodology, and supporting documentation are available in the accompanying `documentation/` folder.

## Processed Dataset

The processed analytical dataset includes information such as:

- Crossing ID
- Street Name
- Trains per Day
- Incident Counts
- Fatalities
- Injuries
- Annual Average Daily Traffic (AADT)
- Geographic Coordinates

The processed datasets are provided in:

- GeoJSON format for spatial visualization and analysis
- Microsoft Excel format for tabular analysis and reporting


## Data Processing

Incident records for Jefferson County were extracted from the FRA Highway–Rail Grade Crossing Incident dataset.

Records from 2015 onward were summarized by crossing and year, then combined with crossing inventory information and geographic coordinates to create the datasets used in this dashboard.


## Documentation

For a detailed description of:

- Data sources
- Data processing workflow
- Methodology
- Dataset structure
- Complete data dictionary

please refer to:

`documentation/` folder


## Notes

This dashboard is intended for visualization and analytical purposes. Users requiring the latest available information should refer to the original data providers.



## Citation

If you use this dashboard, dataset, or any derived analytical products, please cite the associated research publication:

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Under Review: AGU GeoHealth.

Please cite the associated publication when using the datasets or analytical outputs from this project.

## Contact

For questions regarding the dashboard, datasets, methodology, or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham  

- **Website:** [http://avinashu.com/](http://avinashu.com/)
- **Email:** [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- **Phone:** 205-934-1930
=======
# At-Grade Highway–Rail Crossing Safety and Network Dashboard

**Location:** Jefferson County, Alabama  
**Temporal coverage:** Historical totals labelled since 1975; recent period 2015–2025  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/at-grade-incidents-jefferson-county/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize at-grade highway–rail crossing locations, reported incidents, fatalities, injuries, traffic volumes and supporting transportation networks across Jefferson County, Alabama.

The published inventory contains 293 crossing records. A subsequent audit of the three map layers identified all 293 as open, public and at-grade crossings, with unique crossing identifiers and populated spatial coordinates. The dashboard supports descriptive transportation safety and infrastructure planning research, not prediction of future accident risk.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
data/            Spatial data used by the dashboard
dataset/         Processed and downloadable data products
css/             Stylesheets
js/              JavaScript files
legend/          Map legend resources
webfonts/         Font resources
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/at-grade-incidents-jefferson-county/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Highway–rail crossing locations and incident, fatality and injury summaries
- Road network and functional road classification
- North American rail network
- Jefferson County boundary

## Data Sources

- [Federal Railroad Administration (FRA) Highway–Rail Grade Crossing Incident Data (Form 57)](https://data.transportation.gov/Railroads/Highway-Rail-Grade-Crossing-Incident-Data-Form-57-/7wn6-i5b9/about_data) — incident data acquired January 20, 2026.
- [FRA Highway–Rail Crossing Inventory (Form 71)](https://data.transportation.gov/stories/s/Crossing-Inventory-Listing/ejv6-cpdh/) — crossing identifiers, location, infrastructure and traffic attributes.
- [North American Rail Network (NTAD/BTS)](https://catalog-old.data.gov/dataset/north-american-rail-network-lines3), [City of Birmingham GIS mapping files](https://data.birminghamal.gov/dataset/gis-mapping-files), FHWA/ALDOT, [OpenStreetMap](https://www.openstreetmap.org/) and [TIGER/Line](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) — supporting transportation and boundary mapping.

## Processed Datasets

| Product | Contents |
| --- | --- |
| [GeoJSON](dataset/At-Grade%20Railroad%20Crossings-Jefferson%20county.geojson) | Crossing point geometries and attributes |
| [CSV](dataset/At-Grade%20Railroad%20Crossings.csv) | Tabular crossing inventory and period-level summaries |
| [Excel](dataset/At-Grade%20Railroad%20Crossing%20-Jefferson%20county.xlsx) | Tabular analytical product |

Fields include crossing ID, street, incident counts, fatalities, injuries, trains per day, annual average daily traffic (AADT), AADT reference year, latitude and longitude. The inspected downloadable GeoJSON uses EPSG:26929 (NAD83 / Alabama East); separate latitude and longitude fields are in decimal degrees. Current QGIS map layers contain annual fields for 2015–2025 and all-years totals, while the inspected downloadable CSV and GeoJSON contain period-level summaries.

## Methodology Summary

FRA incident records were filtered to Jefferson County, identifiers standardized, and incident and casualty counts summarized by crossing and year. Recent totals use 2015–2025 inclusive; historical totals use available filtered records and are labelled “Since 1975” in the published files. Summaries were joined to crossing inventory records and enriched with geographic and traffic attributes. Supporting roads and rail lines are contextual layers, rather than a verified incident-risk or delay model.

The detailed documentation describes the processing sequence, inventory integration, treatment of incident years and missing values, and the structure of the final crossing datasets.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- Counts describe reported historical events, not crash probabilities, causal effects or risk adjusted for traffic exposure.
- Refer to the technical documentation for historical year-specific interpretation and distinguish historical totals from the 2015–2025 reporting period.
- AADT reference years span 1988–2024 and are not contemporaneous measures of exposure.
- A zero count reflects processed records and missing-value handling, not proof of an incident-free crossing.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Acknowledge the FRA Form 57 and Form 71 datasets and their extraction context, and consult the corresponding source metadata and use conditions. Observe the applicable NTAD/BTS, local GIS, Census and [OpenStreetMap attribution and reuse terms](https://www.openstreetmap.org/copyright).

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

**Versioning:** For reproducible use, record the Git commit or release associated with the data and software used, and cite the archived release identifier or DOI when applicable.

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930