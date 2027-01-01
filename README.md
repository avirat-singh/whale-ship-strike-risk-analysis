# Whale Ship-Strike Risk Analysis: Southern New England Waters

An independent geospatial risk model identifying gaps in whale ship-strike protection off the U.S. Northeast coast.

## Summary

This project combines whale sighting data with AIS vessel traffic data on a shared 0.5° grid to compute a monthly co-occurrence risk score, then validates the results against NOAA's Seasonal Management Areas, NOAA's real-time slow zone advisories, and published migration research.

**Headline finding:** one location (cell 40.5, -70.0) was among the most frequently recurring high-risk cells in the model's own ranking and was independently flagged by NOAA's reactive slow zone system on fourteen separate occasions across the study period, while falling outside every permanent Seasonal Management Area.

> The figures are in the report PDF. GitHub doesn't display the notebook's interactive Plotly maps, so open the notebook in Colab to explore them.

## Contents

- `Right_Whale_Ship_Strike_Risk_Report.pdf`: the full report, with all figures and results
- `whale_risk_analysis.ipynb`: the complete analysis notebook
- `data/`: processed data so the notebook runs without the raw files

## Methods in brief

- 0.5° x 0.5° grid, monthly aggregation
- Risk score = normalised whale density x normalised vessel density
- Kruskal-Wallis test for regional seasonality
- Geometric validation against NOAA's official SMA boundaries
- Cross-validation against historical slow zone advisories (2019-2024)

## Running the notebook

Upload the notebook to Google Colab and put the files from `data/` into a `data/` folder in Colab's file panel. The notebook detects them and skips the raw-data steps. Without `data/`, it rebuilds everything from the raw data sources below.

## Data sources

- Whale sightings: OBIS-SEAMAP, NEFSC Right Whale Aerial Survey (https://seamap.env.duke.edu/dataset/513)
- Vessel traffic: Global Fishing Watch AIS data (https://globalfishingwatch.org/data-download/)
- SMA boundaries: NOAA Fisheries Office of Protected Resources, cached in `data/sma_polygons.geojson`
- Slow zone advisories: compiled from NOAA Fisheries records (`data/noaa_slow_zones_2019-2024_NE_combined.csv`)

The raw whale and vessel datasets are not included because of file size. `data/processed_cell_month.csv` and `data/whale_sightings_filtered.csv` hold the aggregated data used for all analysis. Vessel data is from Global Fishing Watch.

## Requirements

Python 3, pandas, numpy, shapely, geopy, geopandas, scipy, matplotlib, seaborn, plotly

## Limitations

See the report for a full discussion. Key limits: the geographic scope is narrowed to 39.5-42.5°N where survey coverage was sufficient, and vessel data does not distinguish vessel size or speed.

## Author

Avirat Singh, Faculty of Engineering, The University of Sydney
