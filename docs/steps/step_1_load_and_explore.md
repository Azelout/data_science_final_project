# Step 1. Load and explore (done)

## Weight in the grade

- Points: 2.
- Penalties at risk: -2 for a function without header, -2 if the dataset description is missing.
- Effort: done. Only a check is left, and the step must stay correct when other sections are added.

## What the assignment asks, and where it is in the notebook

| Requirement of the PDF | Where |
|---|---|
| Store the data in a structure that allows data manipulation | `load_data` (one pandas DataFrame, the two CSV files joined on `lot_id`, `validate="one_to_one"`) |
| Number of rows and columns | `explore_data`, first printed lines |
| Number of columns and data type of each column | `explore_data` (types per column in the summary table, count per type printed) |
| Missing values per column | summary table, columns `missing` and `missing_pct` |
| Range of values of each variable | summary table, column `range` (min to max for numbers, most frequent values for text), plus `describe()` |
| Markdown describing the meaning of the dataset in human-readable text | section 2, "Dataset description" (what the CQI is, what a lot is, the 3 dimensions, one table per file) |

## Functions already written

| Function | Input | Output |
|---|---|---|
| `download_data(dataset_dir)` | folder of the CSV files | path of this folder (downloads version 1 from Kaggle only if a file is missing) |
| `load_data(dataset_dir)` | folder of the CSV files | one DataFrame, 1337 rows, 26 columns |
| `describe_range(column)` | one column | a short text with the range |
| `summarize_columns(df)` | the DataFrame | summary table, one row per column |
| `explore_data(df)` | the DataFrame | the summary table (also displayed) |

## What is left to check

- The markdown "What the exploration shows" gives numbers of the raw data (1337 lots, 1911 missing values, altitude up to 3850 m, ...). They must still match the output after every change to the notebook. If a later step changes `load_data`, check them again.
- The section numbers will change when new sections are added (`### 3.3 Preprocessing`, ...). Renumber if needed.
- Keep the exploration on the raw data. The cleaned data is shown in step 2, so the two can be compared.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- A heatmap of the missing values per column and per `grading_year`. It shows at once that `color` is missing because of the year, which prepares a decision of step 2.
- A correlation matrix of the 10 sensory scores, to show which scores move together (flavor, aftertaste and balance are probably close).
- A histogram of `total_cup_points` with the class limits (80 and 85) drawn as vertical lines.

## Done when

- [x] All the items of the table above are shown in the executed notebook
- [x] Every function has its three header lines
- [ ] Numbers of the markdown checked again after step 2 and after review 1
- [ ] Later fixes made in many small commits (one function or one markdown cell per commit), not one big commit

## Questions to prepare for the Q&A

- Why do you join the two files with `validate="one_to_one"`? (It stops the notebook if a lot appears twice, so no row is duplicated or lost by the join.)
- Why is `grading_year` a better time axis than `harvest_year`? (Clean integer, no missing value, while `harvest_year` is text in 46 formats.)
- What does `total_cup_points` mean, and how is it calculated? (Sum of the 10 sensory scores, out of 100.)
- Why do you pin version 1 of the Kaggle dataset? (The results stay the same even if the author updates the data.)
- What does the demo do without internet? (The files are already in `dataset/`, so nothing is downloaded.)
