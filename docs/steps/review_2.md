# Review 2. Check of the whole project

## Weight in the grade

- Points: none directly. It protects the 12 points of the notebook, dashboard and repository, and every penalty except the absence one.
- Effort: about 3 % of the remaining work.

## How to run it

- Full check: the `rubric-review` workflow with all 5 dimensions (`headers`, `indicators`, `writing`, `execution`, `repo`), if the team asks for it. This is one of the key moments it was made for.
- Then the manual tests below, which the agents cannot do as well as a person.

## Manual tests

### Fresh clone (what the teacher sees on GitHub)

1. Clone the repository into an empty folder.
2. `uv sync`, then `RUN_DASHBOARD=0 uv run jupyter nbconvert --to notebook --execute notebooks/Ouabdesselam_notebook.ipynb --output /tmp/check.ipynb`.
3. It must work without asking anything.

### Notebook alone (what the teacher runs from DVLC)

The demo uses the notebook uploaded to DVLC, maybe without the rest of the repository.

1. Copy only `Ouabdesselam_notebook.ipynb` into an empty folder and run it.
2. The dataset path is `../dataset`. Check what happens: the files are downloaded from Kaggle and from GitHub (robusta file) into the folder above. Decide if this is acceptable, or change the path logic so it works in both cases (repository and notebook alone). Write the choice in the markdown of section 3.1.
3. Check that the Kaggle download works without a Kaggle account on a new computer. If it does not, write in the notebook header that the repository must be cloned.

### Without internet

- Run the notebook with the network off (files already in `dataset/`). The only thing that may need internet is the map background and the Plotly script in the browser.

## Checklist

- [x] Everything of review 1 is still true (headers, indicators, decisions, writing, Ruff, full run)
- [x] Dashboard: four names, dataset name, four views, HTML export up to date with the last run
- [x] README: every section of step 5, numbers equal to the notebook
- [x] The notebook is saved with its outputs (the teacher can read it without running it)
- [x] File names: `Ouabdesselam_notebook.ipynb`, `Ouabdesselam_slides.pdf`, `Ouabdesselam_dashboard.html`
- [ ] Repository public, last commit pushed

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Read the project as the teacher would and list what makes it different from a basic project. If nothing stands out, pick one idea of the "Going further" sections and do it.

## Done when

- [x] All tests pass, or the open problems are in `docs/PLAN.md` with who fixes them
- [x] One small commit per fix, not one big "Review 2 fixes" commit
