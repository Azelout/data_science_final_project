# Project plan

Plan of the final project, from the current state to the submission. Tick a box when a step is done.

Deadline: last lab session (date to add).

## Current state

- The notebook downloads, loads and explores the dataset (step 1 done).
- uv, Ruff and the dependencies (plotly, dash, mlxtend, scikit-learn, statsmodels, jupyter) are set up.
- The teacher validated the dataset. The GitHub repository is still private: make it public before the deadline (at step 5 at the latest).
- First commit done (notebook, CSV files, plan, uv config). `README.md` is still empty.

## Steps

| Step | Task | Points | Content |
|---|---|---|---|
| 0 | Before starting | | Teacher validates the dataset. Add the dependencies (plotly, dash, mlxtend, scikit-learn, statsmodels, jupyter). First commit with the CSV files. Check that the GitHub repository is public |
| 1 | Load and explore | 2 | `load_data` (join the 2 CSV files on `lot_id`), markdown description of the dataset, `explore_data` (shape, types, missing values, range of each variable) |
| 2 | Preprocessing | avoids -2 | One function per decision (altitude, moisture, `harvest_year`, Presidential merged into Exemplary, 10 wrong countries, 28 robusta lots, missing `color`). Each decision explained in markdown |
| 3a | Grouping query | 1 | Mean score and share of each quality class per country and per processing method |
| 3b | Frequent patterns | 2 | Apriori or FP-Growth on country, variety, processing method, altitude band and quality class. Keep the rules that lead to a quality class, with support, confidence and lift |
| 3c | Temporal query | 2 | Mean score and class mix per `grading_year`, simple forecast (linear trend or Holt smoothing) for 2019 and 2020, with its limits |
| 3d | Spatial query | 2 | Table of country centroids, clustering (KMeans or DBSCAN) on position and quality profile, Plotly map |
| Review 1 | Check | | Check the function headers, the markdown of each indicator and the writing rules against the grading rules |
| 4 | Dash dashboard | 2 | Team names, dataset name, one view per query. A setting so the notebook runs without blocking on the server. HTML export in `presentation/` (no evidence = -2) |
| 5 | README and GitHub | 1 | Goal, team, dataset, install with uv, repository structure, main results |
| Review 2 | Check | | Check the whole project against the grading rules (notebook, dashboard, README, repository) |
| 6 | Slides and demo | 8 | 5-minute talk, `Ouabdesselam_slides.pdf`. Every member must be ready for the Q&A, because the teacher picks the presenter |
| 7 | Bonus, second dataset | +1 | USDA PSD (coffee production per country and year), only when everything else is done |
| Final review | Check and upload | | Last check against the grading rules, then upload the notebook, slides and dashboard to DVLC |

## Checklist

- [ ] 0. Dataset validated, dependencies, first commit, public repository (only the public repository is left)
- [x] 1. Load and explore
- [ ] 2. Preprocessing
- [ ] 3a. Grouping query
- [ ] 3b. Frequent patterns
- [ ] 3c. Temporal query
- [ ] 3d. Spatial query
- [ ] Review 1
- [ ] 4. Dash dashboard and HTML export
- [ ] 5. README
- [ ] Review 2
- [ ] 6. Slides and Q&A preparation
- [ ] 7. Second dataset (bonus)
- [ ] Final review and upload to DVLC

## How we work

- One step at a time. After each function, a short explanation of the choice, another possible option and one question the teacher could ask. Then Ruff and a full run of the notebook.
- Each member can own one query (3a to 3d), know it well and explain it to the others.
- The queries (7 pts) and the presentation (8 pts) are three quarters of the grade. The dashboard stays simple and reuses the figures of the queries.
