# Step 2. Preprocessing

## Weight in the grade

- Points: none alone, but every query (7 points) uses the cleaned data. A wrong country or a robusta lot in the data gives a wrong map and wrong patterns.
- Penalties at risk: -2 if a decision is not documented ("explain why you removed a feature", "document all decisions"), -2 for a function without header.
- Effort: about 10 % of the remaining work. Keep each function short and each explanation clear, because the teacher often asks "why did you remove this?".

## Notebook section

`### 3.3 Preprocessing`, after `3.2 Loading and exploration`. Start with a short markdown that says each problem is explained below (do not mention the earlier Machine Learning project in the notebook).

## Order of the operations

The order matters. Robusta lots are found with their original country, so they must be flagged before the countries are fixed.

1. Flag the robusta lots (with the original country labels).
2. Drop the robusta lots and the lot with no country.
3. Fix the wrong countries.
4. Clean altitude and moisture.
5. Parse `harvest_year`.
6. Merge Presidential into Exemplary.
7. Keep `color` as it is (no imputation), and write why.

## Functions to write

| Function | Input | Output | Decision |
|---|---|---|---|
| `download_robusta(dataset_dir)` | folder of the CSV files | path of `robusta_data_cleaned.csv` | Downloads the robusta file of the original CQI scrape (jldbc/coffee-quality-database, MIT licence) into `dataset/`, only if it is missing, so the demo works offline. |
| `flag_robusta(df, robusta_path)` | DataFrame, path of the robusta file | DataFrame with a new column `species` (Arabica or Robusta) | Match on country + `total_cup_points` + `aroma` + `flavor` + `aftertaste`, rounded to 2 decimals. Columns of the robusta file: `Country.of.Origin`, `Total.Cup.Points`, `Fragrance...Aroma`, `Flavor`, `Aftertaste`. Print the number of matches per country (expected 28: India 13, Uganda 10, United States 2, Ecuador 2, Vietnam 1). |
| `drop_unusable_lots(df)` | DataFrame | DataFrame without the robusta lots and the lot with no country | Robusta is scored with another form, so its quality class cannot be compared with arabica. A lot with no country cannot be placed on the map or grouped by origin. |
| `fix_countries(df)` | DataFrame | DataFrame with corrected `country_of_origin` | The 10 lots labelled `United States` all have a region from another country. Map the region to its country (6 x `Antioquia` to Colombia, `Chikmagalur` to India, `Berastagi` to Indonesia, `Kwanza Norte Province, Angola` to Angola). `Central America` cannot be placed in one country, so drop this lot. Keep `United States (Hawaii)` and `United States (Puerto Rico)` as separate origins, because they are far apart on the map. |
| `clean_altitude(df, max_altitude=2800)` | DataFrame, threshold in meters | DataFrame, altitude above the threshold set to NaN | Coffee does not grow above about 2800 m. Some values are probably in feet. We do not convert them, because we cannot know which ones are in feet. |
| `clean_moisture(df, low=5, high=15)` | DataFrame, bounds in % | DataFrame, moisture outside the bounds set to NaN | Green coffee usually has 10 to 12 % water. Values like 2 % or 28 % are typing errors. |
| `parse_harvest_year(df)` | DataFrame | DataFrame with a numeric `harvest_year` | Keep the first 4-digit year (regex `(?:19\|20)\d{2}`), otherwise NaN. Formats like `4T/10` or `Mayo a Julio` become NaN. `grading_year` stays the main time axis. |
| `merge_quality_classes(df)` | DataFrame | DataFrame with 3 classes | One single lot is Presidential (90+), which is too few for any statistic. It is merged into Exemplary (85+). Give the classes short labels (Commercial, Specialty, Exemplary) and an order, for clean charts. |
| `preprocess_data(df, robusta_path)` | raw DataFrame, robusta path | cleaned DataFrame and a log table | Calls the functions above in order. The log table has one row per decision: name, rows before, rows after, values set to NaN. |

Each function must stay under the Ruff complexity limit (10). Print one line per function (for example "clean_altitude: 9 values above 2800 m set to NaN") so the decisions are visible in the output.

## Decisions to write down without code

These need a markdown sentence, not a function.

- `color` is missing for all the 2010 lots and 79 % of the 2011 lots. It depends on the grading year, not on the coffee, so we do not fill it and we do not use it in the patterns (step 3b).
- `variety` and `processing_method` have missing values. We do not fill them with the most frequent value, because that would create false patterns. A lot with no variety simply has no variety item in Apriori.
- `region` is free text (356 values, typos, `Oromia` and `Oromiya`). Geocoding with Nominatim was tested in the earlier project and failed (`Oriente` placed in Mexico instead of Guatemala). This is why the spatial query uses country centroids.
- `farm_name` and `producer` are not used in the analysis. They are kept in the table but no query needs them.
- Several lots come from the same producer with similar production data. They are kept, because they are different lots graded on different days.

## Markdown cells

- One cell before the functions: a table with one row per problem (problem, evidence with a number from step 1, decision, other possible option).
- One cell after the main block output: the result of the cleaning (number of lots before and after, read from the log table). The numbers must come from the executed code.

## Indicator

- The log table counts lots and values. Explain its columns in one sentence each (no -2 risk if it is described).

## Pitfalls

- Fixing the countries before matching the robusta file loses the 2 US robusta lots.
- If the number of robusta matches is not 28, stop and look: a rounding problem or a country name difference.
- Do not drop rows with missing altitude or moisture. Only the queries that need them filter them.
- Do not overwrite the raw DataFrame: keep `data` (raw) and `clean_data` in the main block, so step 1 stays about the raw data.
- `urllib.request` or `pd.read_csv(url)` both work for the download. Whatever is used goes in the import cell.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- A funnel chart of the lots kept after each cleaning step (1337, then minus robusta, minus wrong countries, ...). It is a strong slide.
- A check of the robusta matching: compare the score distribution of the 28 lots with the arabica lots.
- Look at the altitude values above 2800 m: if dividing by 3.28 gives a plausible altitude for the country, discuss it as evidence that they are in feet.

## Done when

- [x] Every function has its header and is called in `preprocess_data` or the main block
- [x] 28 robusta lots found and removed, 10 wrong US lots fixed or removed, 1 lot without country removed
- [x] The decision table and the result cell are in the notebook, with numbers from the output
- [x] Ruff clean, full run OK
- [x] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Other options to mention if asked

- Robusta: keep it with a `species` column and analyse it apart. Rejected because 28 lots are too few.
- Altitude: convert values in feet to meters. Rejected because nothing tells which values are in feet.
- Presidential: drop the lot. Merging keeps the information that it is a very good lot.

## Questions to prepare for the Q&A

- How did you find the robusta lots, since the dataset has no species column?
- Why 2800 m and not 2500 m?
- Why not fill the missing altitude with the mean of the country?
- How many lots did you remove in total, and does it change the results?
- Why is `color` not used in the frequent patterns?
