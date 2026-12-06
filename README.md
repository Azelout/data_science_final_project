# Specialty coffee quality, a KDD project on the CQI dataset

![Python 3.14](https://img.shields.io/badge/python-3.14-blue)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
![Dashboard: Dash](https://img.shields.io/badge/dashboard-Dash-informational)

This project applies the KDD process (Knowledge Discovery in Databases) to 1337 coffee lots graded by the Coffee Quality Institute (CQI) between 2010 and 2018. It looks for what goes together with a high quality coffee, among the origin, the production choices and the grading year. Four queries study the data from four angles (grouping, frequent patterns, time and space). A Dash dashboard puts their results in one web page. All the code is in one Jupyter notebook.

![Header, key numbers and Grouping tab of the dashboard](docs/images/dashboard_grouping.png)

![Map of the four clusters of coffee origins, Spatial tab of the dashboard](docs/images/dashboard_spatial.png)

## Course

Final project of the course Programming for Data Science, ESILV, taught by Hugo Alatrista-Salas. The assignment is in [docs/Final_project.pdf](docs/Final_project.pdf).

## Team

- Azel Ouabdesselam (team leader)
- Arthur Belloc
- Thomas Pautras
- Vladimir Varenne-Welnovski

## Dataset

[Specialty Coffee Quality and Sensory Profiles (CQI)](https://www.kaggle.com/datasets/abdurrahmanhakanacar/specialty-coffee-quality-and-sensory-profiles-cqi), version 1, from Kaggle. The files are in `dataset/`. The notebook downloads them again with `kagglehub` only if they are missing.

| File | Content |
|---|---|
| `coffee_production_lots.csv` | Origin and production data of each lot (country, region, altitude, variety, processing method, harvest year, grading year, moisture, defects, color) |
| `coffee_sensory_evaluations.csv` | Cupping scores of each lot (10 scores out of 10, the total score out of 100 and the quality class) |
| `robusta_data_cleaned.csv` | Robusta lots of the original CQI scrape, used to find the robusta lots of our dataset |

The two Kaggle files have 1337 rows each. They are joined on `lot_id`, with exactly one row per lot in each file. This gives one table with 26 columns.

The dataset has the three dimensions asked for the project.

- Spatial (where): the country of origin (36 countries), the region and the altitude of the farm.
- Temporal (when): the year the CQI graded the lot (`grading_year`, 2010 to 2018) and the year of the harvest.
- Analytical (what): the production data and the cupping scores.

After the preprocessing, 1307 of the 1337 lots are kept (97.8 %), from 35 origins. The 30 lots removed are 28 robusta lots, 1 lot with no country and 1 lot from "Central America".

### Other sources

- The robusta file comes from the original CQI scrape, in the repository [jldbc/coffee-quality-database](https://github.com/jldbc/coffee-quality-database) (MIT licence). The notebook downloads it into `dataset/` if it is missing.
- The latitude and longitude of each country come from the countries table of the Google DSPL canonical datasets, and from its states table for Hawaii. They are written in the notebook (function `country_centroids`).
