# LA-Olympics-Heat

## About
This repository stores an analysis of heat at LA Olympic Facilities. It has the ultimate purpose of mapping Olympics facilities in LA county colored by their local temperature relative to the overall average LA temperature. It shows that many facilities are on average slightly hotter than the average urban LA temperatures. All analysis is done in the heatanalysis.ipynb, and all data is found in the data folder. 

## Repo Structure
├── data
│   ├── la28-facilities.csv
│   └── tl_2026_us_uac20
│       ├── tl_2026_us_uac20.cpg
│       ├── tl_2026_us_uac20.dbf
│       ├── tl_2026_us_uac20.prj
│       ├── tl_2026_us_uac20.shp
│       ├── tl_2026_us_uac20.shp.ea.iso.xml
│       ├── tl_2026_us_uac20.shp.iso.xml
│       └── tl_2026_us_uac20.shx
├── heatanalysis.ipynb
└── README.md

## Data 
This project used Census data in the form of TIGER shapefiles of urban areas accessed from https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2026&layergroup=Urban+Areas, Landsat data accessed from the Microsoft Planetary Catalog at https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2, and a CSV of 19 LA28 Olympic competition facilities in the LA area. This data is all stored in this repo's data folder.

## References
Microsoft Open Source, Matt McFarland, Rob Emanuele, Dan Morris, & Tom Augspurger. (2022). microsoft/PlanetaryComputer: October 2022 (Version 2022.10.28) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.7261897

Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [dataset]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6.

U.S. Census Bureau. (2026). TIGER/Line shapefiles: Urban areas [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341

Galaz García, C. (2026, October 2). EDS 220 - Working with environmental datasets. University of California, Santa Barbara, Master of Environmental Data Science. https://meds-eds-220.github.io/MEDS-eds-220-course/

