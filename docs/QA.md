# Questions for the Q&A

The questions of every step file in `docs/steps/`, plus the questions that the slides may raise, each with a short answer. A good answer says what we did, why, and the limit. Every number comes from the last run of the notebook.

The teacher picks the presenter of the demo and asks every member questions. So each member answers every question out loud at least once, not only the questions of their own query.

## Data and loading

- Why do you join the two files with `validate="one_to_one"`?
  The notebook stops if a lot appears twice. So no row is duplicated or lost by the join (1337 lots in each file, 1337 after the join).
- Why is `grading_year` a better time axis than `harvest_year`?
  It is a clean integer with no missing value. `harvest_year` is text in 46 formats (`2013/2014`, `March 2010`, `4T/10`).
- What does `total_cup_points` mean, and how is it calculated?
  It is the sum of the 10 taste scores, each out of 10, so the total is out of 100. Below 80 a lot is Commercial, from 80 Specialty, from 85 Exemplary.
- Why do you pin version 1 of the Kaggle dataset?
  The results stay the same even if the author updates the data.
- What does the demo do without internet?
  The CSV files are already in `dataset/`, so nothing is downloaded. Only the country borders of the maps need internet.

## Preprocessing

- How did you find the robusta lots, since the dataset has no species column?
  We downloaded the robusta file of the original CQI scrape (GitHub, MIT licence) and matched each lot on the country, the total score, the aroma, the flavor and the aftertaste. 28 lots match. Robusta is scored on another form, so its class is not comparable, and we removed these lots.
- Why 2800 m and not 2500 m?
  Arabica grows up to about 2800 m in its native forests of Ethiopia, and frost kills it higher up (DaMatta and Ramalho, 2006). The 8 values above 2800 m become normal altitudes for their country if we read them in feet (for example 3280 feet is 1000 m in Guatemala).
- Why not fill the missing altitude with the mean of the country?
  It would invent values for 20 % of the lots and make the countries look more uniform than they are. The queries only use the lots that have an altitude.
- How many lots did you remove in total, and does it change the results?
  30 lots of 1337 (2.2 %). 28 robusta lots, 1 lot with no country and 1 lot from "Central America" (7 countries). The robusta lots had to go, because their class uses another scale. The other two are too few to change a mean.
- Why is `color` not used in the frequent patterns?
  It is missing for 100 % of the 2010 lots and 79.3 % of the 2011 lots. A rule with "color missing" would only describe the grading year, not the coffee.
- Why did you fix the wrong countries before the spatial query?
  8 lots labelled United States had a region from another country (6 Antioquia in Colombia, 1 Berastagi in Indonesia, 1 "Central America"). Left as they are, they would put Colombian lots in the United States on the map.

## Query 1. Grouping

- Why a threshold of 10 lots?
  With 1 or 2 lots, one good lot gives 100 % Exemplary. The origins with fewer than 10 lots are put together in one group, "Other", so every lot is still counted.
- Mexico has the most lots. Why is its mean score low?
  30.5 % of its lots are Commercial (mean 80.89). 205 of its 236 lots were graded in 2010 to 2013, the years of the coffee rust crisis in Mexico. So it is a period more than a country effect.
- Is it fair to say Ethiopian coffee is better, given who sends samples to the CQI?
  Only for the lots sent to the CQI. Producers choose which lots they send, so this is not a random sample of each country. The Wilson interval of the Ethiopian Exemplary share starts at 42.2 %, so the result is not due to the small number of lots (44).
- Why Kruskal-Wallis and not ANOVA?
  The scores are not normal (a long tail of low scores) and the groups have very different sizes. Kruskal-Wallis only uses ranks, so one very bad lot does not change the result much.
- What does an effect size of 0.219 mean?
  Epsilon squared goes from 0 (the group says nothing about the score) to 1 (the group gives the whole order of the scores). 0.219 is a medium effect, close to a large one (0.26). For the processing method it is 0.009, a very small effect.
- Why does the "Unknown" processing method have the best mean score (82.99)?
  The method is missing for 100 % of the 2010 lots and 43.2 % of the Ethiopian lots. 2010 and Ethiopia have high scores, so "Unknown" is not a real method.
- Why a Wilson interval?
  The usual interval (share plus or minus 1.96 standard errors) can go below 0 % or above 100 %, and has a width of zero for an origin with 1 lot.

## Query 2. Frequent patterns

- Explain support, confidence and lift on one of your rules.
  Ethiopia gives Exemplary. 25 of the 1307 lots are Ethiopian and Exemplary, so the support is 1.9 %. 25 of the 44 Ethiopian lots are Exemplary, so the confidence is 56.8 %. 8.1 % of all lots are Exemplary, so the lift is 56.8 / 8.1 = 7.0. An Ethiopian lot is 7 times more often Exemplary than an average lot.
- Why is a rule with 95 % confidence not interesting here?
  78.3 % of the lots are Specialty. Almost any condition gives Specialty with a high confidence. Tanzania + Washed gives Specialty with 100 % confidence (37 lots), but its lift is only 1.28, the highest lift a Specialty rule can have (1 / 0.783).
- Why this minimum support? What happens if you take 0.05?
  0.01 is 14 lots. Exemplary is only 8.1 % of the lots, so a higher support removes its rules. With 0.05 (66 lots) there are 37 rules and no Exemplary rule with a lift of 1.2 or more. With 0.01 and a confidence of 0.1 there are 8.
- Why did you not use `color`?
  See the preprocessing. Its missing values depend on the grading year.
- How does Apriori avoid testing every combination?
  If an itemset is rare, every larger itemset that contains it is also rare. So Apriori never tests the larger ones.
- Why is Natural + 1500 m and above stronger than each condition alone?
  Natural alone has a lift of 1.38 and 1500 m and above alone 1.62. Together they give 4.70. This rule holds mostly in 2014 to 2018 (lift 6.15 on 32 lots, against 1.15 on 10 lots before), so it is a lead, not a firm result.
- Why Apriori and not FP-Growth?
  Apriori is the easiest to explain. FP-Growth finds the same 369 itemsets, so the choice does not change the result.

## Query 3. Temporal

- Why do you trust (or not trust) this forecast?
  We trust the level, not the trend. The slope is -0.12 points per year with p = 0.41, and its sign changes without 2010 or when each year is weighted by its lots. In the backtest on 2016 and 2017, the mean of the past years makes an error of 0.48 points, the linear trend 1.13.
- Why is 2018 not in the fit?
  It has only 6 lots from 5 countries, so its mean is not reliable.
- What does the prediction interval mean?
  If the model is right and nothing changes, the real yearly mean falls inside 95 times out of 100. For the mean of the past years it goes from 80.41 to 84.65.
- Could the decrease of Exemplary lots come from new countries joining the CQI rather than from worse coffee?
  Yes, mostly. 2010 has 10 origins and 36 % Ethiopian lots, 2014 has 23 origins. A mean adjusted for the mix of origins halves the range of the yearly means (2.71 to 1.35 points).
- What is the difference between a linear trend and Holt smoothing?
  The linear trend is one straight line fitted on all the years. Holt updates a level and a trend each year, with weights alpha and beta. Here alpha = 1 and beta = 0, so Holt follows the last value and keeps the first trend.
- Why does the forecast of the Exemplary share look strange?
  The linear trend forecasts -4.07 % for 2019, which is impossible. A straight line only continues the drop after 2010.

## Query 4. Spatial

- Why KMeans and not DBSCAN?
  KMeans can use the position and the quality together. DBSCAN with the haversine distance only groups nearby countries, and with one point per country it leaves 7 origins as noise, among them Brazil, Mexico and China. We show both.
- How did you choose the number of clusters?
  With the elbow of the inertia and the silhouette score. k = 4 gives a silhouette of 0.316. k = 6 is higher (0.343), but one of its clusters has only 1 origin.
- Why do you scale the features?
  Without scaling, the altitude (hundreds of meters) would count much more than the score (a few points). Each feature gets a mean of 0 and a standard deviation of 1.
- Why country centroids and not the regions?
  The region is free text (356 values, typos, Oromia and Oromiya). Automatic geocoding failed (Oriente placed in Mexico instead of Guatemala).
- What does a silhouette score of 0.316 mean?
  It goes from -1 to 1. Above 0.25 the clusters are reasonable, near 0 they overlap. So our clusters exist, but some origins sit between two of them (Indonesia, Guatemala).
- Why `n_init=100`?
  With 10 random starts, only 25 % of 20 seeds give the main solution. With 100 starts, 90 % do.
- Why at least 5 lots per origin, and not 10 as in query 1?
  A clustering needs enough points, and 5 keeps 23 origins. The others stay on the map in light gray.
- Do the other methods agree with KMeans?
  The adjusted Rand index (1 for the same grouping, about 0 for a random one) is 0.582 with Ward, 0.280 with DBSCAN and 0.245 with the taste clusters. Every method keeps Ethiopia, Kenya and Uganda together.

## Dashboard and repository

- How does Dash work?
  It is a Python web server. The layout is a tree of components, and a callback updates a component when an input changes (a setting, a click on the map).
- Show us the dashboard and explain the Spatial tab.
  The map shows each origin at the center of its country, with the size of the dot for the number of lots. A setting switches between KMeans, Ward, DBSCAN and the taste clusters. A click on an origin shows its profile and adds it to the taste comparison of the Grouping tab.
- How do you prove that the dashboard works if we cannot run it?
  `presentation/Ouabdesselam_dashboard.html` is a static copy written at each run. `presentation/Ouabdesselam_dashboard.pdf` is printed from the live app, with the address `127.0.0.1:8050` and the date on each page.
- How do I install and run your project on my computer?
  `uv sync`, then `uv run jupyter lab`, then Run All. Without uv, `pip install -r requirements.txt`.
- Where are the data and the results in your repository?
  The CSV files in `dataset/`, all the code in `notebooks/`, the dashboard copies and the slides in `presentation/`.
- How are the slides made?
  With LaTeX Beamer (`presentation/Ouabdesselam_slides.tex`). The figures are the Plotly figures of the notebook, written as PDF by `export_slide_figures` when `EXPORT_SLIDE_FIGURES` is 1.
