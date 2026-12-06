# Project plan

Plan of the final project, from the current state to the submission. Tick a box when a step is done.

Deadline: last lab session (date to add).

## Current state

- The notebook downloads, loads and explores the dataset (step 1 done).
- uv, Ruff and the dependencies (plotly, dash, mlxtend, scikit-learn, statsmodels, jupyter) are set up.
- The teacher validated the dataset. The GitHub repository is still private: make it public before the deadline (at review 2 at the latest, the team leader does it).
- First commit done (notebook, CSV files, plan, uv config). `README.md` is still empty.
- Step 2 done: 1307 of the 1337 lots kept (28 robusta, 1 lot with no country, 1 Central America lot removed). `dataset/robusta_data_cleaned.csv` is downloaded by the notebook and must be committed with the other CSV files.
- Step 3a done: quality profile per origin and per processing method (class mix, mean score), plus Wilson intervals, Kruskal-Wallis test, taste heatmap and method per origin. `scipy` added as a dependency.
- Step 3b done: Apriori on country, variety, processing, altitude band and class (40 items). Thresholds changed from the step file after testing (support 0.01, confidence 0.1, strong rule = lift >= 1.2, because 0.02 / 0.3 gives no Exemplary rule). Plus Wilson interval of the lift, rules on two periods (2010-2013 vs 2014-2018) and an FP-Growth check.
- Step 3c done: yearly table, linear trend (OLS), Holt, mean of the past years and last value, backtest on 2016-2017, forecast 2019-2020. No real trend (slope -0.12 points per year, p = 0.41). The baselines beat the trend methods in the backtest (MAE 0.48 vs 1.13), so the dashboard shows the mean of the past years (82.5, interval 80.4 to 84.7) as the main forecast. Going further: slope robustness, mean adjusted for the mix of origins, origin mix per year, forecast of the Exemplary share (the linear trend goes below 0 %). New imports `statsmodels.formula.api as smf` and `Holt`.
- Step 3d done: country centroids written in the notebook (Google DSPL countries table, Hawaii from its states table), origin profile (23 of 35 origins with at least 5 lots, 1286 lots), KMeans on latitude, longitude, mean score, share of Exemplary and mean altitude (scaled). k = 4 (elbow, silhouette 0.316, k = 6 has a cluster of 1 origin). `n_init=100` instead of 10, because 10 starts give the main solution in only 25 % of 20 seeds (90 % with 100). Clusters: East Africa (Ethiopia, Kenya, Uganda, mean 84.61, 38.6 % Exemplary), tropical belt Specialty (9 origins), Asia (6), north of Central America with many Commercial lots (Mexico, Honduras, Nicaragua, Haiti, Hawaii). Going further: stability (ARI, agreement per origin), position only vs quality only, Ward with dendrogram, DBSCAN haversine (eps 1500 km), clustering on the six taste scores. New imports `ff`, `make_subplots`, `linkage`, `KMeans`, `AgglomerativeClustering`, `DBSCAN`, `silhouette_score`, `adjusted_rand_score`, `StandardScaler`. The maps need internet to draw the countries (Plotly loads them from its CDN).
- Review 1 done (2026-12-06, rubric-checker plus a full run). Fixed in small commits: 7 preprocessing steps (not 8), epsilon² 0.219 is a medium effect (scale of Mangiafico, rcompanion), taste gaps of 0.5 point at most, no more mention of the "step plan" or "step 7", descriptions of the columns of `describe_holt`, `count_items`, `compare_dbscan_eps`, `compare_feature_sets` and `compare_groupings`, reasons for the altitude bands, the 8 varieties, moisture 5 to 15 % (ICO resolution 420, export range 8 to 12.5 %), eps 1500 km, `min_samples=2` and the 20 % limit of the origin mix, decision to keep the high defect counts, axis titles of every chart, period colors that are not the class blues, no lambda or unpacking left, one-line headers, shorter sentences. `compare_dbscan_eps` now lists the origins of each group (`group_list`).
- Step 4 done: Dash dashboard in section 3.8. Header with the four names, the dataset and the GitHub link, 4 key numbers, one tab per query. Callbacks: grouping by country or by method, origins compared on taste, rules filtered by class and minimum lift (table with a CSV download button), method of the map (KMeans, Ward, DBSCAN, taste), and a click on an origin of the map shows its profile and adds it to the taste comparison of the Grouping tab (linked views). The reading texts of the tabs are written from the tables, not typed by hand. The tables use `dash-ag-grid` (new dependency), because Dash 4 warns that `dash_table.DataTable` will be removed. The tables are shared with the callbacks through a `dcc.Store`. `RUN_DASHBOARD=0` skips the server, `JUPYTER_MODE = "external"` prints the link `127.0.0.1:8050`. Evidence: `presentation/Ouabdesselam_dashboard.html` (written by the main block at each run, plotly.js inside, 15 charts and 5 tables) and `presentation/Ouabdesselam_dashboard.pdf` (one page per tab, printed from the live app with headless Chrome, the address and the date at the bottom of each page).
- Step 5 done in the repository (2026-12-06): `README.md` with every section of the step file (title and summary, course, team, dataset, installation, how to run, repository structure, KDD method with a Mermaid diagram and the function names, main results, limits, deliverables). The numbers of "Main results" were checked against the outputs of a full run. Going further: badges (Python 3.14, uv, Ruff, Dash) and two screenshots of the dashboard in `docs/images/` (taken from the HTML export with headless Chrome). The install and run commands were tested on a fresh clone (`uv sync`, full run with `RUN_DASHBOARD=0`, Ruff). Description and topics added on GitHub. Left: make the repository public, then check the link in a private window.
- Review 2 done (2026-12-07). A fresh clone runs with `uv sync` and a full run, without any question. The notebook also runs with the network cut off (CSV files already in `dataset/`). Run alone in an empty folder (the DVLC case), it crashed at the HTML export because `../presentation/` was missing. Fixed with `find_project_dir`: the notebook uses the folders of the repository when they are there, and its own folder otherwise. Section 3.1 and the README explain it. The Kaggle download works with no Kaggle settings. A rubric-checker found no penalty (headers, indicator markdown, writing rules, Ruff, README and notebook numbers equal to the outputs, dashboard names and views, file names). One README sentence now says that Peru joins East Africa in the taste clusters. The HTML export is equal to the last run (once the random Plotly ids are removed).
- Step 6 slides done (2026-12-07). `presentation/Ouabdesselam_slides.tex` (LaTeX Beamer, 16:9) builds `Ouabdesselam_slides.pdf` with `latexmk`, with no error and no overfull box. 8 slides tell one story ("What makes a great coffee?"): title, dataset, KDD and cleaning, one slide per query with its figure and key numbers, dashboard and conclusion. The speech of each slide is in a `\note` (`Ouabdesselam_slides_notes.pdf`, built from `Ouabdesselam_slides_notes.tex`). 10 backup slides after `\appendix` (cleaning log, Apriori thresholds, rules per period, all rules, backtest and trend robustness, mix of origins, choice of k, Ward, DBSCAN, ARI of the groupings). The figures come from the notebook (`export_slide_figures`, run only with `EXPORT_SLIDE_FIGURES=1`, `kaleido` added as a development dependency, so `requirements.txt` does not change). The dashboard screenshot was taken from the live app with headless Chrome. Every number of the slides was checked against the outputs of a full run. `docs/QA.md` gathers the Q&A questions of every step file with short answers. The README explains how to build the slides and links them. Left: rehearsals, the demo script by each member, the Q&A out loud.

## Steps

Each step has a detailed file in `docs/steps/` (points, functions, markdown, indicators, pitfalls, Q&A). Start with `docs/steps/README.md`.

| Step | Task | Points | Content | Detail |
|---|---|---|---|---|
| 0 | Before starting | | Teacher validates the dataset. Add the dependencies (plotly, dash, mlxtend, scikit-learn, statsmodels, jupyter). First commit with the CSV files. Check that the GitHub repository is public | [step_0_before_starting.md](steps/step_0_before_starting.md) |
| 1 | Load and explore | 2 | `load_data` (join the 2 CSV files on `lot_id`), markdown description of the dataset, `explore_data` (shape, types, missing values, range of each variable) | [step_1_load_and_explore.md](steps/step_1_load_and_explore.md) |
| 2 | Preprocessing | avoids -2 | One function per decision (altitude, moisture, `harvest_year`, Presidential merged into Exemplary, 10 wrong countries, 28 robusta lots, missing `color`). Each decision explained in markdown | [step_2_preprocessing.md](steps/step_2_preprocessing.md) |
| 3a | Grouping query | 1 | Mean score and share of each quality class per country and per processing method | [step_3a_grouping_query.md](steps/step_3a_grouping_query.md) |
| 3b | Frequent patterns | 2 | Apriori or FP-Growth on country, variety, processing method, altitude band and quality class. Keep the rules that lead to a quality class, with support, confidence and lift | [step_3b_frequent_patterns.md](steps/step_3b_frequent_patterns.md) |
| 3c | Temporal query | 2 | Mean score and class mix per `grading_year`, simple forecast (linear trend or Holt smoothing) for 2019 and 2020, with its limits | [step_3c_temporal_query.md](steps/step_3c_temporal_query.md) |
| 3d | Spatial query | 2 | Table of country centroids, clustering (KMeans or DBSCAN) on position and quality profile, Plotly map | [step_3d_spatial_query.md](steps/step_3d_spatial_query.md) |
| Review 1 | Check | | Check the function headers, the markdown of each indicator and the writing rules against the grading rules | [review_1.md](steps/review_1.md) |
| 4 | Dash dashboard | 2 | Team names, dataset name, one view per query. A setting so the notebook runs without blocking on the server. HTML export in `presentation/` (no evidence = -2) | [step_4_dashboard.md](steps/step_4_dashboard.md) |
| 5 | README and GitHub | 1 | Goal, team, dataset, install with uv, repository structure, main results | [step_5_readme_and_github.md](steps/step_5_readme_and_github.md) |
| Review 2 | Check | | Check the whole project against the grading rules (notebook, dashboard, README, repository) | [review_2.md](steps/review_2.md) |
| 6 | Slides and demo | 8 | 5-minute talk, `Ouabdesselam_slides.pdf`. Every member must be ready for the Q&A, because the teacher picks the presenter | [step_6_slides_and_demo.md](steps/step_6_slides_and_demo.md) |
| 7 | Bonus, second dataset | +1 | USDA PSD (coffee production per country and year), only when everything else is done | [step_7_second_dataset.md](steps/step_7_second_dataset.md) |
| Final review | Check and upload | | Last check against the grading rules, then upload the notebook, slides and dashboard to DVLC | [final_review.md](steps/final_review.md) |

## Checklist

- [ ] 0. Dataset validated, dependencies, first commit, public repository (only the public repository is left)
- [x] 1. Load and explore
- [x] 2. Preprocessing
- [x] 3a. Grouping query
- [x] 3b. Frequent patterns
- [x] 3c. Temporal query
- [x] 3d. Spatial query
- [x] Review 1
- [x] 4. Dash dashboard and HTML export
- [ ] 5. README (written and tested on a fresh clone, description and topics added on GitHub, only the public repository is left)
- [x] Review 2 (left for the team leader: make the repository public, push, save the notebook with its outputs before the upload)
- [ ] 6. Slides and Q&A preparation (slides, notes, backup slides and Q&A list done, rehearsals and demo runs left for the team)
- [ ] 7. Second dataset (bonus)
- [ ] Final review and upload to DVLC

## How we work

- Creativity is what the grade rewards (PDF, section 5). This plan is a minimum: at each step, do what it asks, then go as far as possible. Each file of `docs/steps/` has a "Going further" section with ideas, and any other idea is welcome if every member can explain it.
- One step at a time. After each function, a short explanation of the choice, another possible option and one question the teacher could ask. Then Ruff and a full run of the notebook.
- Each member can own one query (3a to 3d), know it well and explain it to the others.
- The queries (7 pts) and the presentation (8 pts) are three quarters of the grade. The dashboard stays simple and reuses the figures of the queries.

## Open problems after review 1

- The notebook is committed without outputs (every code cell has an empty output, even after "Save the notebook after a full run"). A grader who opens the file sees no table and no chart. Save it with its outputs before the upload to DVLC (final review). Who: the team leader, who uploads.
- The yearly mean (query 3), the k-choice chart and the dendrogram (query 4) use the Specialty blue for data that is not a class. It is kept on purpose (one blue for "the main series"), but a member must be ready to explain it.
- A few sentences still have 36 to 38 words (decision of the altitude check, limits of query 3, limits of query 4). Not a penalty, to shorten if there is time.
- The HTML export is written again at each run of the main block, with new random ids for the Plotly charts. So git always shows it as changed after a run. Commit it only when the dashboard really changes.
- If the dashboard changes, print the PDF again (open `127.0.0.1:8050`, print each tab, merge the 4 pages), so the PDF and the HTML show the same thing.
- Test `JUPYTER_MODE = "external"` and `"inline"` on the computer of the demo, and keep the one that works best.
- README. If a number of the notebook changes, update "Main results". If the dashboard changes, take the two screenshots of `docs/images/` again.
- Slides. If a number of the notebook changes, update the slides and `docs/QA.md`, then run the notebook with `EXPORT_SLIDE_FIGURES=1` and build the PDF again (`latexmk -pdf` for the slides and for the notes). If the dashboard changes, take `presentation/figures/dashboard.png` again (live app, headless Chrome, window 1440 x 810, scale 2).
- Slides. The figure text is small on slides 4 and 7 (20 rows of origins, a world map). Check from the back of the room on the projector, and zoom in the dashboard during the demo if needed.
- Slides. Choose who presents each slide (the notes say "owner of query 1" and so on) and write the names in the notes. Rehearse twice with a timer, under 5 minutes.
- The PowerShell commands of the README ("Without uv" and "Without the server") were not tested. A member with Windows should try them.
- `requirements.txt` is a copy of `uv.lock` for pip users (tested with pip and a full run on a fresh clone). After each `uv add` or `uv remove`, write it again with `uv export --format requirements-txt --no-hashes --no-dev -o requirements.txt` and commit it with `uv.lock`, so the two files never differ.

## Ideas to make each query stronger (review 1)

- 3a: a bootstrap interval of the mean score per origin, to show the uncertainty of the mean as well as the uncertainty of the Exemplary share.
- 3b: the same rules without the country items, to see which production choices (method, altitude, variety) matter once the origin is left out.
- 3c: test the forecast for 2019 to 2020 on real later lots (CQI 2022 to 2023 on Kaggle, same columns), as a check outside the training years.
- 3d: run the clustering again with 10 lots per origin instead of 5, to show which clusters stay the same.
