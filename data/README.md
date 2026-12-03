# Data

## Data Sources

We use American Community Survey (ACS) 1-Year estimates from 2021 to 2024, provided by the U.S. Census Bureau.

- B25070: Gross Rent as a Percentage of Household Income
- B25091: Mortgage Status by Selected Monthly Owner Costs as a Percentage of Household Income
- B19013: Median Household Income
- B25077: Median Value of Owner-Occupied Housing Units

We also use Census geographic boundary files and metropolitan delineation files to map metropolitan areas and check geographic changes over time.

## Data Files

| File | Description |
|---|---|
| `acs_metro_full.csv` | Full processed metropolitan area dataset |
| `acs_metro_web.csv` | Selected fields for the dashboard |
| `acs_metro_web_with_comparability.csv` | Dashboard data with geographic comparability information |
| `data_dictionary.csv` | Field definitions and data sources |
| `cb_2020_us_cbsa_5m.json` | 2020 CBSA geographic boundaries |
| `cb_2024_us_cbsa_5m.json` | 2024 CBSA geographic boundaries |

## Data Preprocessing

The [housing_eda.ipynb](../files/housing_eda.ipynb) notebook downloads, combines, cleans, and explores the ACS data. It calculates housing affordability indicators and checks whether metropolitan areas are comparable across years.

Run all notebook cells in order to reproduce the processed CSV files. Missing source files are downloaded automatically, and the results are saved in the `outputs/` folder.

## Source Links

- ACS Data: https://www.census.gov/programs-surveys/acs/data.html
- Cartographic Boundary Files: https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html
- Metropolitan Delineation Files: https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html