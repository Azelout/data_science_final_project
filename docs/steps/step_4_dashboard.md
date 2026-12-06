# Step 4. Dash dashboard and HTML export

## Weight in the grade

- Points: 2.
- Penalties at risk: -2 if the dashboard does not work or if there is no evidence that it works (HTML or PDF file). -2 for a function without header.
- Effort: about 10 % of the remaining work. The dashboard reuses the figures of the queries. It must first work and be clear. Then interactivity and linked views are where creativity shows.

## What the assignment asks

- Organize the results of the four queries (grouping, patterns, temporal, spatial).
- Show the names of the team members and the name of the dataset.
- The app is launched from the main block of the notebook.
- Evidence that it works: `presentation/Ouabdesselam_dashboard.html` or `.pdf`.

## Notebook section

`### 3.8 Dashboard`. The import cell gets `from dash import Dash, dcc, html` (and `Input`, `Output` if there is a callback).

## Layout

```
+---------------------------------------------------------------+
| Specialty Coffee Quality and Sensory Profiles (CQI)           |
| Team: Azel Ouabdesselam (leader), Arthur Belloc,              |
|       Thomas Pautras, Vladimir Varenne-Welnovski              |
| GitHub: link     Dataset: Kaggle link                         |
+---------------------------------------------------------------+
| 4 key numbers: lots after cleaning, countries, years, mean    |
+---------------------------------------------------------------+
| Tabs: Grouping | Patterns | Temporal | Spatial                |
|   one or two figures + 2 or 3 sentences of reading per tab    |
+---------------------------------------------------------------+
```

- One tab per query (`dcc.Tabs`), so each view stays readable.
- Each tab has a short text that says how to read the figure (the same idea as the markdown of the indicator, shorter).
- The rules of query 2 are shown as a table (`dash_table.DataTable` or an `html.Table`), with the rules converted to text.

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `make_header()` | nothing | Dash component | title, team names, dataset name, GitHub link |
| `make_tab(title, figures, text)` | tab title, list of figures, short text | `dcc.Tab` | one function for every tab, so there is little code |
| `build_dashboard(figures, rules_table, key_numbers)` | figures of the 4 queries, rules table, key numbers | Dash app | builds the layout |
| `run_dashboard(app, run=True)` | the app, a flag | nothing | starts the server only if `run` is true |
| `export_dashboard_html(figures, rules_table, path)` | the same content, output path | path of the file | writes a static HTML page with the header and every figure (`fig.to_html(full_html=False, include_plotlyjs=...)`). The charts stay interactive in the file |

## Running without blocking the notebook

The notebook must run from top to bottom during the demo and during the checks with nbconvert.

- A constant at the top, `RUN_DASHBOARD`, read from an environment variable with `True` as default. The check command sets it to false: `RUN_DASHBOARD=0 uv run jupyter nbconvert --execute ...`.
- In Jupyter, `app.run(jupyter_mode="inline")` shows the app inside the notebook, `jupyter_mode="external"` prints a link to open it in the browser. Test both before the demo and keep the one that works best on the computer used for the demo.
- Write in a markdown cell how to open the dashboard, so any member can do it.

## Interactivity

The PDF does not ask for it, but creativity is what the grade rewards. Start with one callback, then add more (see "Going further").

- A dropdown to choose a quality class in the Patterns tab, which filters the rules.
- Or a dropdown to choose an origin, which shows its profile.

## Evidence that it works

1. `export_dashboard_html` writes `presentation/Ouabdesselam_dashboard.html` at each run of the main block (reproducible, nothing to do by hand). Embed plotly.js once in the file (`include_plotlyjs=True` for the first figure, `False` for the others) so the file opens without internet.
2. A PDF of the live app: open it in the browser, print each tab to PDF, and merge into `presentation/Ouabdesselam_dashboard.pdf`. The URL `127.0.0.1:8050` visible on the pages shows that the app really runs.
3. Commit both files.

## Pitfalls

- A port already in use (8050) makes `app.run` fail at the second run. Restart the kernel or pass another port.
- Do not build new figures in the dashboard. Reuse the figure functions of the queries, so the dashboard and the notebook always show the same numbers.
- Check the names of the four members and the dataset name in the HTML export too.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Linked views: a click on an origin of the map filters the other tabs (cross-filtering with a callback on `clickData`).
- Filters for the year range and the quality class that update every chart.
- A small "compare two origins" view with their sensory profiles side by side.
- A button to download the rules table or the origin profiles as CSV.

## Done when

- [ ] The app opens from the main block and every tab shows its figures
- [ ] Header with the four names, the dataset name and the GitHub link
- [ ] `presentation/Ouabdesselam_dashboard.html` (and the PDF) created and committed
- [ ] Full run with `RUN_DASHBOARD=0` works, Ruff clean
- [ ] Changes made in many small commits (one tab, one callback or one export per commit), not one big commit

## Questions to prepare for the Q&A

- How does Dash work? (A Python web server, the layout is a tree of components, a callback updates a component when an input changes.)
- Show us the dashboard and explain the Spatial tab.
- How do you prove that the dashboard works if we cannot run it?
