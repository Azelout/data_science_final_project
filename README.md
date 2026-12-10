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

## Installation

The team uses [uv](https://docs.astral.sh/uv/) to install Python and the libraries. A `requirements.txt` file is also given for the people who can only use pip.

### With uv (recommended)

Install uv first with [its installation guide](https://docs.astral.sh/uv/getting-started/installation/). If Python is already on the computer, `pip install uv` (or `pipx install uv`) also works, without admin rights. On Windows, `winget install astral-sh.uv` is another option. Then run these commands.

```bash
git clone https://github.com/Azelout/data_science_final_project.git
cd data_science_final_project
uv sync
```

`uv sync` reads `.python-version` and `uv.lock`. It installs Python 3.14 if it is missing, then the exact versions of the libraries used by the team (pandas, numpy, plotly, dash, dash-ag-grid, mlxtend, scikit-learn, scipy, statsmodels, kagglehub, jupyter and ruff).

### Without uv (pip only)

`requirements.txt` has the same library versions as `uv.lock`. This way needs Python 3.14 already installed, because pip cannot install Python itself.

On Linux or macOS.

```bash
git clone https://github.com/Azelout/data_science_final_project.git
cd data_science_final_project
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, in PowerShell.

```powershell
git clone https://github.com/Azelout/data_science_final_project.git
cd data_science_final_project
py -3.14 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

With the virtual environment active, the commands of the next section work without `uv run` (for example `jupyter lab` instead of `uv run jupyter lab`).

## How to run

### Notebook and dashboard

1. Start Jupyter with `uv run jupyter lab`.
2. Open `notebooks/Ouabdesselam_notebook.ipynb` and run all the cells (Run, then Run All Cells). A full run takes a few seconds.
3. At the end, the main block starts the Dash server in the background and prints a link. Open http://127.0.0.1:8050/ in a browser. The notebook is not blocked while the server runs.

To see the dashboard below the cell instead, set `JUPYTER_MODE = "inline"` in section 3.8 of the notebook. If port 8050 is already used (for example by another notebook), restart the kernel or change `DASHBOARD_PORT`.

### Without the server

If the environment variable `RUN_DASHBOARD` is 0, the main block does not start the server. We use this command to check that the notebook runs from top to bottom.

```bash
RUN_DASHBOARD=0 uv run jupyter nbconvert --to notebook --execute notebooks/Ouabdesselam_notebook.ipynb --output /tmp/check.ipynb
```

The same check on Windows, in PowerShell.

```powershell
$env:RUN_DASHBOARD = "0"
uv run jupyter nbconvert --to notebook --execute notebooks/Ouabdesselam_notebook.ipynb --output "$env:TEMP\check.ipynb"
```

### Internet

- The CSV files are already in `dataset/`, so the notebook runs without internet. A missing file is downloaded again from Kaggle or GitHub.
- The notebook also runs alone, outside the repository (for example in an empty folder). It then creates `dataset/` and `presentation/` next to itself and downloads the files from Kaggle and GitHub. This needs internet, but no Kaggle account.
- The maps load the country borders from the Plotly website, so they need internet to draw the countries.

### Code quality

The code follows the [Ruff](https://docs.astral.sh/ruff/) rules written in `pyproject.toml` (Ruff reads the code cells of the notebook too).

```bash
uv run ruff check .
uv run ruff format --check .
```

Ruff cannot check the comment header of each function (purpose, input and output), so we check them by hand.

### Slides

The slides are written in LaTeX Beamer (`presentation/Ouabdesselam_slides.tex`). Their figures are the Plotly figures of the notebook, written as PDF files in `presentation/figures/` by `export_slide_figures`. Writing an image needs the `kaleido` package (a development dependency, installed by `uv sync`) and the Chrome browser, so the notebook writes the figures only when `EXPORT_SLIDE_FIGURES` is 1.

```bash
EXPORT_SLIDE_FIGURES=1 RUN_DASHBOARD=0 uv run jupyter nbconvert --to notebook --execute notebooks/Ouabdesselam_notebook.ipynb --output /tmp/check.ipynb
cd presentation
latexmk -pdf Ouabdesselam_slides.tex          # the slides
latexmk -pdf Ouabdesselam_slides_notes.tex    # the same slides with the speech of each one, to rehearse
latexmk -c                                    # remove the build files
```

If Chrome is missing, `uv run plotly_get_chrome` installs it. Without LaTeX, upload the `.tex` file and the `figures/` folder to Overleaf.

## Repository structure

```
data_science_final_project/
├── dataset/                              CSV files (downloaded again by the notebook if missing)
│   ├── coffee_production_lots.csv        origin and production data, 1337 lots
│   ├── coffee_sensory_evaluations.csv    cupping scores, 1337 lots
│   └── robusta_data_cleaned.csv          robusta lots of the original CQI scrape
├── docs/
│   ├── Final_project.pdf                 assignment of the course
│   └── images/                           screenshots of the dashboard used in this README
├── notebooks/
│   ├── Ouabdesselam_notebook.ipynb       the main deliverable, with all the code
│   └── Ouabdesselam_notebook.html        the executed notebook as a web page (readable without Jupyter)
├── presentation/
│   ├── Ouabdesselam_dashboard.html       static copy of the dashboard, written at each run
│   ├── Ouabdesselam_dashboard.pdf        live dashboard printed from the browser, one page per tab
│   ├── Ouabdesselam_slides.tex           source of the slides (LaTeX Beamer)
│   ├── Ouabdesselam_slides.pdf           slides of the talk, built from the source
│   ├── Ouabdesselam_slides_notes.tex     same slides with the speech of each one (to rehearse)
│   ├── Ouabdesselam_slides_notes.pdf     speaker notes, built from the source
│   └── figures/                          figures of the slides (PDF from the notebook) and a dashboard screenshot
├── .gitignore                            files that git does not track (.venv, LaTeX build files, lecture notes)
├── .python-version                       Python version used by uv (3.14)
├── pyproject.toml                        dependencies and Ruff rules
├── requirements.txt                      same versions as uv.lock, for pip (made with uv export)
├── uv.lock                               exact versions of all the libraries
└── README.md                             this file
```

There is no Python package. All the analysis code is in the notebook, which runs on its own from top to bottom.

## Method

The notebook follows the five steps of the KDD process. Each step is a group of functions with its own markdown cells. The main block at the end of the notebook calls them in order and starts the dashboard.

```mermaid
flowchart LR
    A["Kaggle CSV files<br>1337 lots"] --> B["Selection<br>load_data, explore_data"]
    B --> C["Preprocessing<br>preprocess_data<br>1307 lots"]
    C --> D["Transformation<br>groups, items,<br>yearly table, origins"]
    D --> Q1["Query 1<br>grouping"]
    D --> Q2["Query 2<br>Apriori"]
    D --> Q3["Query 3<br>trend and forecast"]
    D --> Q4["Query 4<br>clustering"]
    Q1 --> E["Interpretation<br>Dash dashboard"]
    Q2 --> E
    Q3 --> E
    Q4 --> E
```

| KDD step | What we do | Main functions |
|---|---|---|
| Selection | Download the two CSV files, join them on `lot_id` and explore the 26 columns (types, missing values, range of each variable) | `download_data`, `load_data`, `explore_data` |
| Preprocessing | One function per decision. Remove the robusta lots and the lot with no country, fix the wrong countries (the lot from "Central America" is removed), set impossible altitudes and moisture values to NaN, read the first year of `harvest_year`, merge Presidential into Exemplary. A log table shows what each step changed | `preprocess_data`, `flag_robusta`, `drop_unusable_lots`, `fix_countries`, `clean_altitude`, `clean_moisture`, `parse_harvest_year`, `merge_quality_classes` |
| Transformation | Group the lots by origin and by processing method. Turn each lot into a basket of items (country, variety, method, altitude band, class). Build one row per grading year, and one row per origin with its position and quality profile | `quality_profile`, `build_items`, `yearly_summary`, `country_centroids`, `origin_profile`, `scale_features` |
| Mining | Apriori, linear trend, moving average and two simple baselines with a backtest, DBSCAN on the position (haversine distance) then KMeans on the position and the quality | `mine_quality_rules`, `forecast_all`, `backtest`, `dbscan_origins`, `cluster_origins`, `compare_dbscan_kmeans` |
| Interpretation | One markdown cell per indicator and per result, Plotly charts with titles and units, and a Dash dashboard with one tab per query | the `plot_` functions, `build_dashboard`, `export_dashboard_html` |

## Main results

The numbers come from the executed notebook, on the 1307 lots kept after the preprocessing.

### Query 1. Grouping (quality per origin and per processing method)

- Ethiopia is the best origin, with a mean score of 85.48 and 56.8 % of Exemplary lots (44 lots). Mexico, the largest origin (236 lots), has 30.5 % of Commercial lots.
- The origin matters much more than the processing method. The gap between the best and the worst mean score is 5.02 points for the origin (Ethiopia 85.48, Nicaragua 80.46), and only 1.53 points for the method.
- The lots with no processing method have the best mean score (82.99). This is not a real method. The method is missing for all the 2010 lots and for 43.2 % of the Ethiopian lots.

### Query 2. Frequent patterns (Apriori)

- With a minimum support of 0.01 and a minimum confidence of 0.1, Apriori finds 152 rules toward a quality class. 42 of them are strong (lift of at least 1.2), 29 rest on at least 20 lots, and 3 of the 31 rules with two conditions are redundant (the second condition adds nothing).
- Ethiopia → Exemplary has a lift of 7.0 (25 of 44 lots). Natural + altitude of 1500 m and above → Exemplary has a lift of 4.7, while each condition alone is weak (lift 1.38 for Natural and 1.62 for the altitude).
- Mexico → Commercial has a lift of 2.24, but it holds only in 2010 to 2013, when 205 of the 236 Mexican lots were graded. A Specialty rule can never have a lift above 1.28, because 78.3 % of the lots are Specialty.

### Query 3. Temporal (change over time and forecast)

- The yearly mean score has no real trend. The slope on 2010 to 2017 is -0.117 points per year, 7.5 times less than the typical change from one year to the next (0.87 points), and it changes sign without 2010 or when each year is weighted by its number of lots. The moving average over 3 years goes down then up again.
- About half of the change between years comes from the mix of origins. Once the effect of the origin is removed, the range of the yearly means goes from 2.71 to 1.35 points.
- In the backtest on 2016 and 2017, the moving average of the last 3 years, the mean of the past years and the last value (mean absolute error 0.48 points) beat the linear trend (1.13). The moving average is also the best by far on the share of Exemplary lots (3.12 points of %, against 7.49 or more). So our forecast for 2019 and 2020 is the mean of the last 3 years, 82.61.

### Query 4. Spatial (clustering of the origins)

- Step 1, DBSCAN on the position only, with the haversine distance and eps = 2000 km (chosen with the distance of each origin to its nearest neighbor). It finds three groups, East Africa (5 origins, 23.6 % Exemplary), Central and South America (9 origins, 20.8 % Commercial) and Asia (7 origins). Brazil and Hawaii are far from every other origin, so DBSCAN leaves them alone (noise).
- Step 2, KMeans with k = 4, on the position, the quality and the altitude of the 23 origins with at least 5 lots (k chosen with the elbow of the inertia), gives four clusters. East Africa (Ethiopia, Kenya, Uganda, mean score 84.61, 38.6 % Exemplary), a tropical belt of regular Specialty origins (9 origins), Asia (6 origins), and Mexico, Honduras, Nicaragua, Haiti and Hawaii (28.9 % Commercial).
- We run KMeans with 100 starts instead of 10. With 10 starts, only 25 % of 20 random seeds give the main solution, against 90 % with 100 starts.
- Comparing the two steps shows what the quality adds to the map. The East African group of DBSCAN splits in two with KMeans: Tanzania (2.5 % Exemplary) and Malawi (0 %) leave Ethiopia, Kenya and Uganda. So the high quality comes from these three origins, not from the whole region. In the same way, the American group splits between the Specialty origins (Colombia, Costa Rica, Guatemala, ...) and the origins with many Commercial lots (Mexico, Honduras, Nicaragua, Haiti).

## Limits

- Short time series. The grading years go from 2010 to 2018, so the forecast models are fitted on only 8 yearly means, and 2018 has only 6 lots. One year (2010) can change the sign of the trend, and the backtest has only 2 test years.
- Non-random samples. Producers choose which lots they send to the CQI, and the origins graded change every year (10 in 2010, 23 in 2014). So the results describe the graded lots, not all the coffee of a country, and a change over time can be a change of the mix of origins.
- Country centroids. The region is free text with 356 different values, and automatic geocoding placed some regions in the wrong country. So each origin is one point at the center of its country. Large countries such as Brazil, China or Mexico become one point, far from some of their coffee regions.
- Links, not causes. A grouping or a rule shows that two things go together, not that one causes the other.
- Missing values that depend on the year. The processing method and the color are missing for all the 2010 lots, so these columns say more about the year of grading than about the coffee.

## Deliverables

- Notebook: [notebooks/Ouabdesselam_notebook.ipynb](notebooks/Ouabdesselam_notebook.ipynb)
- Dashboard, static copy: [presentation/Ouabdesselam_dashboard.html](presentation/Ouabdesselam_dashboard.html). GitHub does not display HTML pages, so download the file and open it in a browser. The charts stay interactive (hover, zoom), but the settings and the click on the map need the Python server.
- Dashboard, printed from the live app: [presentation/Ouabdesselam_dashboard.pdf](presentation/Ouabdesselam_dashboard.pdf), one page per tab
- Slides: [presentation/Ouabdesselam_slides.pdf](presentation/Ouabdesselam_slides.pdf), 9 slides for a 5-minute talk, then backup slides for the questions. Source in [presentation/Ouabdesselam_slides.tex](presentation/Ouabdesselam_slides.tex), speaker notes in [presentation/Ouabdesselam_slides_notes.pdf](presentation/Ouabdesselam_slides_notes.pdf)
