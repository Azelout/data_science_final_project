# Step 3a. Grouping query

## Weight in the grade

- Points: 1 (the smallest query).
- Penalties at risk: -2 for each indicator without markdown, -2 for a function without header.
- Effort: about 5 % of the remaining work. Do the basic version first, clean and well explained, then use the time left to go further (see "Going further").

## Question answered

Which origins and which processing methods give the best coffee? For each country and each processing method: how many lots, what mean score, what share of each quality class, and the worst number of serious defects.

## Notebook section

`### 3.4 Query 1. Grouping (quality per origin and per processing method)`

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `quality_profile(df, group_column, min_lots=10)` | cleaned DataFrame, column to group by, minimum number of lots | table with one row per group | `groupby` + `agg`: number of lots, mean and standard deviation of `total_cup_points`, max of `category_one_defects`. Then `pd.crosstab(..., normalize="index")` for the share of each quality class. Groups with fewer than `min_lots` lots are put together in "Other (fewer than 10 lots)". Sorted by mean score. |
| `plot_class_mix(profile, title)` | table of `quality_profile` | Plotly figure | 100 % stacked horizontal bars (one bar per group, one color per class), sorted by share of Exemplary. Hover shows the number of lots and the mean score. |
| `plot_mean_score(profile, title)` | table of `quality_profile` | Plotly figure | Bar chart of the mean score per group, with the standard deviation as error bar. |

The same function is used twice (`country_of_origin` and `processing_method`), so there is less code to explain.

## Indicators to describe in markdown

| Indicator | How it is calculated | How to read it |
|---|---|---|
| Number of lots | count of lots per group | below 10 lots, a mean or a share is not reliable |
| Mean score | mean of `total_cup_points` (points out of 100) | 80 is the limit of Specialty, 85 of Exemplary |
| Standard deviation of the score | spread of the scores in the group | a small value means the lots of this origin are regular |
| Share of each class | lots of the class in the group / lots in the group x 100 | the three shares add up to 100 % |
| Max serious defects | max of `category_one_defects` | the worst lot of the group, one bad lot can make it high |

## Figures

- Class mix per country (main figure, reused in the dashboard and in the slides).
- Mean score per processing method.
- Titles, axis labels with units ("Mean total cup points (out of 100)", "Share of lots (%)"). Use the same three class colors in every chart of the project (Commercial, Specialty, Exemplary), defined once in a constant.

## Interpretation (after the run)

A markdown cell that reads the results with numbers from the output. What we expect to find, to check against the real output:

- Origin is the strongest link with quality. Ethiopia has 56.8 % of its lots Exemplary, Mexico 30.5 % Commercial, Colombia, Brazil and Taiwan about 90 % Specialty (Honduras only 82.7 %).
- Rare origins (fewer than 10 lots) are not more often Exemplary, 6.4 % against 8.1 % for all lots. An earlier note said 17 % against 8 %, but neither the cleaned nor the raw data (6.1 %) confirms it. Selection bias is still a limit to state (producers choose which lots they send), but not a finding of this query.
- The difference between processing methods is much smaller than between countries (epsilon² 0.009 against 0.219), and the method is linked with the country (natural processing for 60.6 % of Brazil, 54.8 % of Hawaii and 38.6 % of Ethiopia). Say that a grouping query shows a link, not a cause.

## Pitfalls

- A country with 1 lot can have 100 % Exemplary. This is why the `min_lots` threshold exists. Write the threshold in the markdown.
- Missing `processing_method` (150 lots, 11.5 % after cleaning) must not become a group called "nan" by accident. The notebook calls it "Unknown" and explains that it is not a random sample (missing for the 2010 and most 2011 lots, and for 43.2 % of the Ethiopian lots).

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- A sensory profile per origin of the six taste scores for the main countries. It shows how they taste, not only how good they are. Done as a heatmap of the gap to the mean of all lots, not a radar chart (the gaps are below 0.5 point, a radar would need an axis that does not start at 0).
- A statistical test (Kruskal-Wallis) to check that the score differences between countries are not due to chance.
- A confidence interval on the share of Exemplary, so small origins show their uncertainty in the chart.

## Done when

- [x] Two tables and two figures in the notebook, produced from the main block
- [x] One markdown before (what, how, how to read) and one after (results with numbers)
- [x] Ruff clean, full run OK
- [x] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Other options to mention if asked

- Median instead of mean (less sensitive to one very bad lot).
- Group by country and processing method together (pivot table), but many cells would have very few lots.

## Questions to prepare for the Q&A

- Why a threshold of 10 lots?
- Mexico has the most lots. Why is its mean score low?
- Is it fair to say Ethiopian coffee is better, given who sends samples to the CQI?
