# Detailed steps

One file per step of `docs/PLAN.md`. Each file gives the points at stake, the penalties it protects against, the functions to write, the markdown cells, the figures, the indicators to describe, the traps to avoid, ideas to go further, a "done when" checklist and the questions to prepare for the Q&A.

## Creativity is what the grade rewards

The PDF says it clearly (section 5, Deliverables): the grade "will depend on their creativity and how well they follow the instructions provided earlier". The steps of this folder are a minimum, not a limit.

- At every step, first do what the file asks (it secures the points and avoids the penalties), then go as far as possible.
- Every file ends with a "Going further" section with ideas. They are examples only. Any other idea is welcome: a new analysis, a better chart, a link between two queries, an extra method to compare.
- One condition: every member must be able to explain what was added, because any member can be asked about it in the Q&A.
- The effort shares below are a guide for the minimum. Extra time goes where it makes the project different from the others.

## Where the points are

| Part of the grade | Points | Share of the 20 points | Files |
|---|---|---|---|
| Load and explore | 2 | 10 % | `step_1_load_and_explore.md` |
| Queries (grouping 1, patterns 2, temporal 2, spatial 2) | 7 | 35 % | `step_3a` to `step_3d` |
| Dash dashboard | 2 | 10 % | `step_4_dashboard.md` |
| Public GitHub repository | 1 | 5 % | `step_0_before_starting.md`, `step_5_readme_and_github.md` |
| Slides, demo and Q&A | 8 | 40 % | `step_6_slides_and_demo.md` |
| Second dataset (bonus) | +1 | | `step_7_second_dataset.md` |

## Penalties (they can cost more than a whole task)

| Mistake | Penalty | Protected by |
|---|---|---|
| Code not in functions, or no informative README | -2 | every step, `step_5` |
| One function without its header (`# Function ...`, `# Input:`, `# Output:`) or a decision not documented | -2 | every step, `step_2`, reviews |
| Dashboard does not work, or no evidence (HTML or PDF) | -2 | `step_4` |
| An indicator without a markdown description | -2 for each one | `step_3a` to `step_3d`, `review_1` |
| A team member absent on the day | -8 | `step_6` |

## How to split the effort

The effort for the minimum follows the points. A step that gives 1 point should not take as long as a step that gives 2. Time left after the minimum goes to the "Going further" ideas.

| Step | Suggested share of the remaining work |
|---|---|
| 2. Preprocessing | 10 % (not graded alone, but every query depends on it) |
| 3a. Grouping query | 5 % |
| 3b. Frequent patterns | 12 % |
| 3c. Temporal query | 12 % |
| 3d. Spatial query | 12 % |
| 4. Dashboard and export | 10 % |
| 5. README | 4 % |
| Reviews (1, 2 and final) | 8 % |
| 6. Slides, demo and Q&A | 22 % |
| 7. Bonus | 5 % (only if everything else is done) |

## Files

| Order | File |
|---|---|
| 0 | `step_0_before_starting.md` |
| 1 | `step_1_load_and_explore.md` |
| 2 | `step_2_preprocessing.md` |
| 3a | `step_3a_grouping_query.md` |
| 3b | `step_3b_frequent_patterns.md` |
| 3c | `step_3c_temporal_query.md` |
| 3d | `step_3d_spatial_query.md` |
| Review 1 | `review_1.md` |
| 4 | `step_4_dashboard.md` |
| 5 | `step_5_readme_and_github.md` |
| Review 2 | `review_2.md` |
| 6 | `step_6_slides_and_demo.md` |
| 7 | `step_7_second_dataset.md` |
| Final | `final_review.md` |

## Rules shared by every step

- All the code is in `notebooks/Ouabdesselam_notebook.ipynb`. Every step is a function with its three header lines, and key lines have a comment.
- New imports go in the single import cell at the top (section 1).
- Every new function is called from the main block, in the KDD order (Step 1 data collection, Step 2 preprocessing, Step 3 indicators, Step 4 dashboard).
- Every indicator has a markdown cell that says what it represents, how it is calculated and how to read it. The numbers written in markdown come from the executed code.
- Every chart is a Plotly chart with a title, axis labels and units, so the dashboard can reuse it.
- After each function: `uv run ruff check .`, `uv run ruff format .`, then a full run with `uv run jupyter nbconvert --to notebook --execute notebooks/Ouabdesselam_notebook.ipynb --output /tmp/check.ipynb`.
- Writing rules of `CLAUDE.md` (no long dash, no semicolon, few colons, no bold, B2 English).
- Commit often, in many small commits rather than one big commit at the end. One commit = one change (one function, one chart, one markdown cell or one fix), with a short message that says what it does (for example "Draw the clusters on a world map"). The notebook must still run after each commit. Small commits show the work of the team on GitHub, are easy to review, and one wrong change can be undone without losing the others.
