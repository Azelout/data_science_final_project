# Step 0. Before starting

## Weight in the grade

- Points: part of the GitHub point (1 point, "public repository").
- Penalty at risk: -2 if the code is not in a GitHub repository with an informative README (the README itself is step 5).
- Effort: very small, but it blocks the GitHub point if it is forgotten.

## Current state

| Item | State |
|---|---|
| Dataset validated by the teacher | done |
| Dependencies (plotly, dash, mlxtend, scikit-learn, statsmodels, jupyter, kagglehub) | done |
| Ruff config in `pyproject.toml` | done |
| First commit (notebook, CSV files, plan, uv config) | done |
| Repository public on GitHub | to do |
| Deadline date written in `docs/PLAN.md` | to do |
| Every member can run the notebook on their own computer | to check |

## What to do

1. Write the date of the last lab session in `docs/PLAN.md` (line "Deadline").
2. Add the three other members as collaborators of the GitHub repository (Settings, Collaborators), so everyone can commit.
3. Each member clones the repository, runs `uv sync`, then runs the notebook from top to bottom with `uv run jupyter lab`. This is the first rehearsal of the demo: the teacher can pick any member to run it.
4. Make the repository public (Settings, General, Danger Zone, Change visibility). It can stay private while the work is in progress, but it must be public at step 5 at the latest.
5. Open the link of the notebook header (`https://github.com/Azelout/data_science_final_project`) in a private browser window to check that it works without being logged in.

## Pitfalls

- A private repository at the deadline means the teacher cannot open it: the GitHub point is lost and the README penalty can apply.
- The CSV files must stay in the repository ("code, data and results" are asked). Do not add `dataset/` to `.gitignore`.
- Only the team leader pushes from their account if that is the team rule. Commits are made locally, then pushed.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- A GitHub Actions workflow that runs Ruff and the full notebook on every push, with a badge in the README. It shows that the project runs on a clean machine.
- One branch per member and pull requests reviewed by another member, so the history shows that everyone worked on the project.

## Done when

- [ ] Deadline date written in the plan
- [ ] Every member has run the notebook once on their computer
- [ ] Repository public, link checked in a private window
- [ ] Changes made in many small commits (one task per commit), not one big commit
