# Step 7. Second dataset (bonus)

## Weight in the grade

- Points: +1 extra point ("enrich your results" or "interpret your results" with a second dataset).
- Penalties at risk: the same rules apply to the new code (-2 for a function without header, -2 for an indicator without markdown). A bonus done badly can cost more than it gives.
- Effort: about 5 % of the remaining work. Start it only when steps 1 to 6 and review 2 are done.

## Chosen dataset

USDA FAS PSD Coffee (public domain): coffee production and exports per country and year, from 1960. Download page: https://apps.fas.usda.gov/psdonline/app/index.html#/app/downloads

Why this one: it fixes the weakest point of the project, the short time axis of query 3 (8 yearly points). Other candidates are listed in `CLAUDE.md` (CRU climate, FAOSTAT, CQI 2022 to 2023).

## Notebook section

`### 3.9 Second dataset (coffee production, USDA)`. Add the reference to the second dataset in the notebook header and the README.

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `download_psd(dataset_dir)` | folder | path of the CSV file | downloads the coffee file only if it is missing, and stores it in `dataset/` so it is in the repository |
| `load_psd(path, countries)` | path, list of our origins | table (country, year, production) | keeps the attribute "Production" and our origins only. Production is in thousands of 60 kg bags |
| `harmonize_country_names(psd)` | table | table with the names of our dataset | for example "Vietnam" and "Viet Nam". Print the origins that are not found |
| `production_vs_quality(psd, profile)` | production table, origin profile of query 4 | one row per origin | mean production 2010 to 2018 next to the mean score and the share of Exemplary |
| `plot_production_vs_quality(table)` | table | Plotly figure | scatter plot: x production (log scale), y mean score, size number of lots |

Optional: apply the same linear trend and Holt forecast of query 3 to the production of one big origin (Brazil, Colombia), where the series has more than 50 years. This shows the forecast method on a series long enough for it.

## Indicators to describe in markdown

- Mean production per origin (thousands of 60 kg bags per year, 2010 to 2018).
- The link between production and quality: do the big producers send lower scored lots? (A correlation is not a cause. Producers choose which lots they send to the CQI, so the lots are not a random sample of each country. Query 1 did not find that small origins are more often Exemplary.)

## Pitfalls

- Country names differ between sources. Check every origin.
- Hawaii and Puerto Rico are probably not separate in the PSD data. Say how they are handled.
- Taiwan may be missing or under another name.
- Do not let the bonus break the notebook: run the full notebook again and the reviews after adding it.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Use two external datasets: USDA production for the long series and CRU climate data (temperature and rainfall) to explain the quality differences between origins.
- Use the CQI 2022 to 2023 lots to check the forecast of query 3 against real values.

## Done when

- [ ] Data in `dataset/`, functions with headers, called from the main block
- [ ] Markdown with the source, the licence, the join decisions and each indicator
- [ ] One figure, also added as a tab or a section of the dashboard and to the HTML export
- [ ] README and slides mention the second dataset
- [ ] Ruff clean, full run OK
- [ ] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Questions to prepare for the Q&A

- Why this second dataset, and what does it add?
- How did you join the two datasets?
- What do you conclude from the production and quality chart?
