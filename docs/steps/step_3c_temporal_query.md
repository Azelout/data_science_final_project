# Step 3c. Temporal query and forecast

## Weight in the grade

- Points: 2 (the PDF asks to "apply the forecasting techniques covered in the course").
- Penalties at risk: -2 for each indicator without markdown (yearly mean, class share, trend, forecast, error), -2 for a function without header.
- Effort: about 12 % of the remaining work. The method is simple, the value is in the honest discussion of its limits.

## Question answered

How did the quality of the graded lots change between 2010 and 2018, and what can we expect for 2019 and 2020?

## Notebook section

`### 3.6 Query 3. Temporal (change over time and forecast)`

## Data to use

- Time axis: `grading_year` (clean integer, no missing value). Not `harvest_year`.
- 2018 has only 6 lots. Show it in the table, but fit the forecast on 2010 to 2017 and say why.
- One row per year: about 8 points to fit a model. Say clearly that this is very short.

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `yearly_summary(df)` | cleaned DataFrame | table with one row per year | number of lots, number of countries, mean and standard deviation of `total_cup_points`, share of each class (`groupby("grading_year")` + `crosstab`) |
| `fit_linear_trend(yearly, last_year=2017)` | yearly table | fitted model and slope | OLS from statsmodels (score = a + b x year), weighted or not by the number of lots. The slope b is the change in points per year |
| `forecast_trend(model, years=(2019, 2020))` | fitted model, years | table with the forecast and its 95 % prediction interval | `model.get_prediction(...).summary_frame()` gives the interval |
| `forecast_holt(yearly, years=(2019, 2020))` | yearly table | table with the Holt forecast | `Holt` (statsmodels, exponential smoothing with a trend) as a second method to compare |
| `backtest(yearly, test_years=(2016, 2017))` | yearly table | table with the error of each method | fit on 2010 to 2015, forecast 2016 and 2017, compare with the real values. Mean absolute error in points |
| `plot_yearly_scores(yearly, forecasts)` | yearly table, forecasts | Plotly figure | line of the mean score per year, forecast as a dashed line with the interval as a band, number of lots in the hover |
| `plot_class_share_by_year(yearly)` | yearly table | Plotly figure | stacked area or stacked bars of the class shares per year |

If time is short, keep the linear trend and the backtest, and drop Holt. The linear trend is the easiest to explain.

## Indicators to describe in markdown

| Indicator | How it is calculated | How to read it |
|---|---|---|
| Number of lots and countries per year | count per `grading_year` | shows that the sample changes a lot from year to year (10 countries at the start, 26 later) |
| Yearly mean score | mean of `total_cup_points` of the lots graded that year | points out of 100 |
| Yearly class share | lots of the class that year / lots that year x 100 | how the mix of quality changes |
| Trend slope | slope of the linear fit | points gained or lost per year |
| Forecast 2019 and 2020 | value of the trend (or of Holt) for these years | a central value, not a certainty |
| Prediction interval | 95 % interval given by the OLS model | the real value should fall inside 95 times out of 100, if the trend stays the same |
| Mean absolute error of the backtest | mean of the absolute difference between forecast and real value for 2016 and 2017 | the typical error of the method, in points |

## Limits to write in a markdown cell

- Only 8 yearly points: any model is fragile, and the interval is wide.
- 2018 has 6 lots, so it is not used to fit.
- The lots are not a random sample: the countries and producers who send samples change every year (10 countries, then 26). A change of the mean can be a change of the mix, not of the quality.
- Known events are not in the model, for example the coffee rust crisis in Mexico in 2012 to 2015.
- A linear trend cannot go on forever (the score is capped at 100).
- The second dataset (step 7, USDA production since 1960) can give a longer series.

## Interpretation (after the run)

- Expected from the earlier project, to check with the output: lots graded in 2016 to 2018 are about 87 % Specialty and only 5 % Exemplary.
- Compare the two methods with the backtest error, and say which one is used in the dashboard.

## Pitfalls

- statsmodels can warn that the series is too short for Holt. Read the warning and write it in the limits rather than hide it.
- Do not fit on the class share and the score with two different year ranges without saying it.
- The x axis must show whole years (no 2014.5).

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Separate the change of quality from the change of mix: compute the yearly mean only for the origins graded every year, and compare it with the mean of all lots.
- Forecast the share of Exemplary as well as the mean score.
- An animated map (`animation_frame="grading_year"` in Plotly) that shows the origins graded each year. It links the temporal and the spatial queries.
- Check the forecast against real data with the CQI 2022 to 2023 lots (see step 7).

## Done when

- [x] Yearly table, forecast table, backtest table and two figures in the notebook
- [x] Markdown before (method), indicators described, limits cell, interpretation with numbers from the output
- [x] Ruff clean, full run OK
- [x] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Other options to mention if asked

- ARIMA: needs many more points, not suitable for 8 values.
- Forecast the share of Exemplary instead of the mean score (same method, another target).
- Monthly data would give more points, but the dataset only has the year.

## Questions to prepare for the Q&A

- Why do you trust (or not trust) this forecast?
- Why is 2018 not in the fit?
- What does the prediction interval mean?
- Could the decrease of Exemplary lots come from new countries joining the CQI rather than from worse coffee?
- What is the difference between a linear trend and Holt smoothing?
