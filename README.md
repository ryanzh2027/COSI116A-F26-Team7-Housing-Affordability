# U.S. Housing Affordability Explorer

COSI 116A — Information Visualization  
Fall 2026 | Team 7 | Brandeis University

## Overview

This project explores housing affordability across U.S. metropolitan areas from 2021 to 2024. The dashboard includes four linked views: a map, a trend chart, a scatterplot, and a ranking chart.

Users can explore housing burden rates for renters and homeowners with mortgages, burden gaps, median household income, and median home values.

## Live Website

https://ryanzh2027.github.io/COSI116A-F26-Team7-Housing-Affordability/

## Setup

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Start a local web server:

   `python3 -m http.server 8000`

4. Open http://localhost:8000 in Chrome or Firefox.

## How to Use

- Select a year and housing indicator on the map.
- Select metropolitan areas to compare their data across the linked views.
- Use the trend chart to explore changes over time.
- Use the scatterplot to compare housing indicators.
- Use the ranking chart to find metropolitan areas with high or low values.

## Data and Preprocessing

The project uses ACS 1-Year data from the U.S. Census Bureau for 2021–2024.

The [housing_eda.ipynb](files/housing_eda.ipynb) notebook includes data downloading, cleaning, exploratory analysis, indicator calculations, and geographic comparability checks.

To reproduce the processed data, open the notebook in Jupyter Notebook or VS Code and run all cells in order. Missing source files are downloaded automatically, and the processed CSV files are saved in the `outputs/` folder.

The processed data is already included in the repository. Running the notebook is not required to use the dashboard.

## Project Structure

- `index.html`: Main project website.
- `data/`: Processed data, geographic boundary files, and data dictionary.
- `files/`: Presentation slides, demo video, and data preprocessing notebook.
- `images/`: Screenshots and design sketches.
- `js/`: D3 visualization and interaction code.
- `css/`: Website and visualization styles.
- `lib/`: JavaScript libraries.
- `favicons/`: Website icons.