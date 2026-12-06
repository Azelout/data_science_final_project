# Step 3d. Spatial query and clustering

## Weight in the grade

- Points: 2 (the PDF asks to "apply the spatial clustering techniques covered in the course").
- Penalties at risk: -2 for each indicator without markdown (cluster profile, silhouette, ...), -2 for a function without header.
- Effort: about 12 % of the remaining work. The map is the most visual result of the project, it will be on the slides and in the dashboard.

## Question answered

Do the coffee origins form groups that are close on the map and have a similar quality profile? For example a group of East African origins with many Exemplary lots, and a group of Central American origins with mostly Specialty lots.

## Notebook section

`### 3.7 Query 4. Spatial (clustering of origins)`

## Why country centroids

`region` is free text and automatic geocoding gives wrong places (see step 2, and do not mention the earlier project in the notebook). So each origin is placed at the center of its country. Say this choice and its limit (a big country like Brazil is reduced to one point) in the markdown.

## Data to use

- Cleaned data of step 2 (wrong US lots fixed, robusta removed). This matters: without the fix, Colombian lots would be placed in the United States.
- One row per origin. Keep only origins with at least 5 lots for the clustering (the profile of an origin with 1 lot means nothing). Show the other origins on the map in grey, with the reason in the hover.

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `country_centroids()` | nothing | DataFrame (country, latitude, longitude) | a static table written in the notebook, one row per origin of the dataset. Hawaii and Puerto Rico get their own point. Write the source of the coordinates in the markdown (for example the Google DSPL countries table or Natural Earth) |
| `origin_profile(df, centroids, min_lots=5)` | cleaned DataFrame, centroids | one row per origin | number of lots, mean altitude, mean score, share of Exemplary, share of Commercial, latitude, longitude. Check that every origin has a centroid (stop with a clear message if one is missing) |
| `choose_k(features, k_values=range(2, 7))` | scaled features | table with inertia and silhouette for each k | used to choose the number of clusters |
| `cluster_origins(profile, k, features)` | profile table, number of clusters, list of columns | profile table with a `cluster` column | `StandardScaler` then `KMeans(n_clusters=k, n_init=10, random_state=0)` |
| `cluster_summary(profile)` | clustered profile | one row per cluster | mean of each feature, number of origins and of lots, list of the origins |
| `plot_origin_map(profile)` | clustered profile | Plotly figure | `px.scatter_geo` with latitude and longitude, color = cluster, size = number of lots, hover with the profile. Using our own coordinates avoids any problem with country names |
| `plot_choose_k(scores)` | table of `choose_k` | Plotly figure | inertia (elbow) and silhouette for each k |

## Features for the clustering

- Position: latitude and longitude.
- Quality: mean score, share of Exemplary (maybe share of Commercial).
- Production: mean altitude.
- All features are scaled (mean 0, standard deviation 1), otherwise the altitude (in meters) would weigh more than the score.
- Say in the markdown how much the position weighs: 2 features out of 5. If the clusters only follow the map, or only the quality, explain it.

## Indicators to describe in markdown

| Indicator | How it is calculated | How to read it |
|---|---|---|
| Origin profile (lots, mean score, share of Exemplary, mean altitude) | aggregates per origin, like query 3a | the "identity card" of each origin |
| Cluster | KMeans puts each origin in the group with the closest center | origins in the same cluster are close on the map and in quality |
| Inertia | sum of the squared distances of each origin to its cluster center | goes down when k goes up. The "elbow" suggests a good k |
| Silhouette score | between -1 and 1, how much closer an origin is to its own cluster than to the next one | above 0.25 the clusters are reasonable, near 0 they overlap |
| Cluster profile | mean of each feature in each cluster | gives a name to each cluster, for example "high and very good" |

## Interpretation (after the run)

- Give a short name to each cluster from its profile, and list its origins.
- Link it with queries 3a and 3b (Ethiopia and Kenya again, Mexico again).
- Expected, to check with the output: an East African group with high scores, a Central and South American group with mostly Specialty lots.

## Pitfalls

- Latitude and longitude used as plain numbers is a simplification (the Earth is round). For countries this is acceptable, say it.
- With about 25 origins, KMeans results can change with the starting point. Fix `random_state` and use `n_init=10`.
- Do not choose k only because the map looks nice. Use the silhouette and the elbow, and say why.
- Côte d'Ivoire, Laos and a few other names need care in the centroid table (spelling as in the dataset).

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Compare KMeans with DBSCAN (haversine distance) and with hierarchical clustering, and show the dendrogram.
- Test the stability of the clusters: run KMeans with several `random_state` values and measure the agreement (adjusted Rand index).
- Cluster the origins on their sensory profile only (the six taste scores), then show on the map if taste follows geography.
- A finer map for one big origin (for example Colombia or Ethiopia) with a small table of region coordinates written by hand.

## Done when

- [x] Centroid table, profile table, choice of k, cluster summary and map in the notebook
- [x] Markdown with the method, the indicators and the interpretation with numbers from the output
- [x] Ruff clean, full run OK
- [x] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Other options to mention if asked

- DBSCAN with the haversine distance on the position only: finds dense geographic groups without choosing k, but it ignores quality and many origins would be "noise".
- Hierarchical clustering with a dendrogram: easy to show, but harder to put on a map.
- Geocode the regions for a finer map: tested and failed (see step 2).

## Questions to prepare for the Q&A

- Why KMeans and not DBSCAN?
- How did you choose the number of clusters?
- Why do you scale the features?
- Why country centroids and not the regions?
- What does a silhouette score of X mean?
