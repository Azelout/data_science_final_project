# Review 1. Check after the queries

## Weight in the grade

- Points: none directly. This review protects the 9 points of steps 1 to 3 against the penalties (-2 per function without header, -2 per indicator without markdown, -2 for a decision not documented).
- Effort: about 3 % of the remaining work. One hour that can save several penalties.

## How to run it

- Quick check: ask Claude to "use the rubric-checker agent". It reads the notebook and lists the problems with their penalty.
- Full check (about 10 agents): the `rubric-review` workflow, only if the team asks for it. It runs 5 checkers in parallel (`headers`, `indicators`, `writing`, `execution`, `repo`) and one skeptic per dimension. At this point the useful dimensions are `["headers", "indicators", "writing", "execution"]`.
- Neither tool changes the files. Fix the problems afterwards.

## Checklist

### Functions

- [ ] Every `def` has the three header lines just above it: `# Function ...`, `# Input: ...`, `# Output: ...`. No docstring instead.
- [ ] Key lines have a comment that explains why, not what.
- [ ] No analysis code outside functions, except constants and the main block.
- [ ] No commented-out code.
- [ ] All imports are in the single import cell.

### Indicators

List every indicator of steps 3a to 3d and tick the markdown that describes it (what it represents, how it is calculated, how to read it).

- [ ] 3a: number of lots, mean score, standard deviation, share of each class, max serious defects
- [ ] 3b: support, confidence, lift, number of lots of a rule
- [ ] 3c: lots and countries per year, yearly mean, yearly class share, slope, forecast, prediction interval, backtest error
- [ ] 3d: origin profile, cluster, inertia, silhouette, cluster profile

### Decisions

- [ ] Every cleaning decision of step 2 has its markdown (problem, evidence, decision, other option).
- [ ] Every threshold is justified (10 lots, 5 lots, min support, altitude bands, 2800 m, 5 to 15 %).

### Numbers and charts

- [ ] Every number written in markdown is the same as in the executed output.
- [ ] Every chart has a title, axis labels and units, and the class colors are the same everywhere.

### Writing and structure

- [ ] Writing rules of `CLAUDE.md` (no long dash, no semicolon, few colons, no bold, short B2 sentences).
- [ ] Sections numbered in order (`## 1.`, `## 2.`, `### 3.1`, ...).
- [ ] The main block calls every function in KDD order, with `# Step 1: ...` comments.

### Tools

- [ ] `uv run ruff check .` and `uv run ruff format --check .` give no error.
- [ ] Full run with nbconvert works from a fresh kernel.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Ask, for each query, what one more analysis would make it stronger, and write the ideas in `docs/PLAN.md`.

## Done when

- [ ] All boxes ticked, or each open problem written in `docs/PLAN.md` with who fixes it
- [ ] One small commit per fix (for example "Add the header of plot_top_rules"), not one big "Review 1 fixes" commit
