# Step 5. README and GitHub

## Weight in the grade

- Points: 1 (public repository with code, data and results).
- Penalties at risk: -2 if the code is not in a GitHub repository with an informative README. A missing or empty README costs more than the point itself.
- Effort: about 4 % of the remaining work. Write it after the queries, so the main results are real numbers.

## README sections

| Section | Content |
|---|---|
| Title and one paragraph | what the project does: the KDD process on the CQI coffee dataset, four queries and a Dash dashboard |
| Course | Programming for Data Science, ESILV, Hugo Alatrista-Salas |
| Team | the four names, the team leader |
| Dataset | name, Kaggle link, the two CSV files and the join on `lot_id`, the 3 dimensions (spatial, temporal, analytical), number of lots before and after cleaning. Source of the robusta file (jldbc/coffee-quality-database, MIT licence) |
| Installation | `uv sync` (uv is the only tool, give the link to install uv) |
| How to run | `uv run jupyter lab`, open `notebooks/Ouabdesselam_notebook.ipynb`, Run All. How to open the dashboard. How to run the notebook without the server (`RUN_DASHBOARD=0`) |
| Repository structure | the tree of folders with one line per file or folder |
| Method | one line per KDD step: selection, preprocessing, transformation, mining, interpretation |
| Main results | 2 or 3 lines per query, with the numbers of the executed notebook |
| Limits | short time series, non-random samples, country centroids |
| Deliverables | links to the notebook, the slides and the dashboard export in `presentation/` |

## Other tasks on GitHub

- Make the repository public if it is not done yet (step 0), and check the link in a private window.
- Add a short description and topics on the GitHub page (for example data-science, kdd, dash, coffee).
- Check that `dataset/`, the notebook with its outputs and `presentation/` are all in the repository.
- The writing rules of `CLAUDE.md` apply to the README.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Screenshots or a short GIF of the dashboard at the top of the README.
- A small diagram of the KDD pipeline with the function names of each step.
- Badges (Python version, Ruff, the CI workflow of step 0).

## Done when

- [x] Every section of the table is in `README.md`
- [x] The numbers of "Main results" are the same as in the notebook
- [ ] Repository public, link checked in a private window
- [x] The install and run commands tested on a fresh clone (see review 2)
- [x] Changes made in many small commits (one README section per commit), not one big commit

## Questions to prepare for the Q&A

- How do I install and run your project on my computer?
- Where are the data and the results in your repository?
