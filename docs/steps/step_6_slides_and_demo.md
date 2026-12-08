# Step 6. Slides, demo and Q&A

## Weight in the grade

- Points: 8, the biggest part of the grade (40 %).
- Penalty at risk: -8 if one member is absent. The teacher picks the member who runs the demo just before it starts, and asks every member questions at the end.
- Effort: about 22 % of the remaining work, most of it in rehearsal, not in the design of the slides.

## The session

1. A 5-minute talk with slides (`presentation/Ouabdesselam_slides.pdf`, made with LaTeX Beamer).
2. A demo with the notebook uploaded to DVLC, by the member chosen by the teacher.
3. Q&A with all members.

## Slides (about 8 slides, 40 seconds each)

| # | Slide | Content | Time |
|---|---|---|---|
| 1 | Title | project title, dataset, four names, GitHub link | 10 s |
| 2 | Dataset | what the CQI is, 1337 lots, 36 countries, 2010 to 2018, the 3 dimensions | 30 s |
| 3 | KDD process and cleaning | the 5 KDD steps as a line, the main cleaning decisions with numbers (robusta, wrong countries, outliers) | 45 s |
| 4 | Query 1, grouping | class mix per country figure, one sentence of result | 35 s |
| 5 | Query 2, patterns | 2 or 3 rules with support, confidence and lift, one sentence on why lift matters | 45 s |
| 6 | Query 3, temporal | yearly score with the forecast, the main limit | 40 s |
| 7 | Query 4, spatial | the cluster map, the name of each cluster | 40 s |
| 8 | Dashboard and conclusion | a screenshot of the dashboard, 3 take-away points, limits and next steps | 35 s |

- One message per slide, written as the slide title (for example "Origin is the strongest link with quality").
- Figures exported from the notebook (same figures as the dashboard), large and readable.
- The writing rules of `CLAUDE.md` apply to the slides.
- Every number on a slide comes from an output of the executed notebook. Check them again if the notebook changes.

## Slides in LaTeX (Beamer)

The slides are made with LaTeX Beamer, not with Google Slides or PowerPoint. The source is plain text in the repository, so every member can review a change in a diff, and the PDF can be built again with one command.

### Files

| File | Content |
|---|---|
| `presentation/Ouabdesselam_slides.tex` | the source, one `frame` per slide |
| `presentation/figures/` | the figures of the slides, exported from the notebook (PDF), and the dashboard screenshot (PNG) |
| `presentation/Ouabdesselam_slides.pdf` | the compiled slides, committed (it is the deliverable) |

Add the LaTeX build files to `.gitignore` (`*.aux`, `*.log`, `*.nav`, `*.out`, `*.snm`, `*.toc`, `*.vrb`, `*.fls`, `*.fdb_latexmk`), so that only the source, the figures and the PDF are committed.

### Build

- In `presentation/`, run `latexmk -pdf Ouabdesselam_slides.tex`. It runs `pdflatex` as many times as needed and writes `Ouabdesselam_slides.pdf` next to the source. `latexmk -c` removes the build files.
- `pdflatex` is enough, because the slides are in English with no special font.
- A member without LaTeX on their computer can use Overleaf: upload the `.tex` file and the `figures/` folder, and compile there. The committed PDF must still be built from the source of the repository.

### Template

- `\documentclass[aspectratio=169]{beamer}`: 16:9 format, like the projector and the dashboard screenshots.
- A simple theme with few colours (for example the default theme, with `\setbeamertemplate{navigation symbols}{}` to hide the navigation icons and a slide number in the footer).
- The title slide uses `\title`, `\author` (the four names), `\institute` (ESILV, Programming for Data Science) and the GitHub link with `\url` (package `hyperref`, already loaded by Beamer).
- The message of each slide goes in `\frametitle`. Under it, one large figure (`\includegraphics[width=\textwidth,height=0.75\textheight,keepaspectratio]{figures/...}`) and at most one or two short lines of text.
- The rules of query 2 go in a small table (package `booktabs`), with support, confidence and lift.

### LaTeX traps for our writing rules

- `--` and `---` print a long dash in LaTeX. Never type them in the text.
- `%` starts a comment in LaTeX. Write `\%` for a percentage (for example `56.8\,\%`).
- `\textbf` and `\emph` are bold and italic. Use them rarely, like in markdown.
- `_` and `&` must be written `\_` and `\&` in the text (for example a column name like `total\_cup\_points`).

### Figures for the slides

- Export the same Plotly figures as the dashboard to PDF with `fig.write_image(path)`. The PDF is a vector image, so the text stays sharp on the projector.
- `write_image` needs the `kaleido` package (version 1.0 or more) and Chrome or Chromium on the computer. If Chrome is missing, `plotly_get_chrome` installs it.
- Add `kaleido` as a development dependency only (`uv add --dev kaleido`, then commit `uv.lock`). `requirements.txt` is exported without the development packages, so the notebook on DVLC does not need it.
- In the notebook, one function `export_slide_figures(figures, folder)` (with the graded header) writes each figure to `presentation/figures/`. The main block calls it only when the constant `EXPORT_SLIDE_FIGURES` is `True`. Its default value is `False`, so the notebook still runs on a computer without Chrome (DVLC, or the computer of the demo).
- Export with a fixed size that fits a 16:9 slide (for example `width=1200, height=650`) and a larger font (`fig.update_layout(font_size=18)` on a copy of the figure), so that the axis labels can be read from the back of the room.
- Slide 8 uses a screenshot of the running dashboard (PNG), like the images of `docs/images/`.

## Who speaks

- One member per part, for example one member per query, with the leader on the introduction and the conclusion. Each member owns the query they present (see "How we work" in `docs/PLAN.md`).
- Every member must still be able to present any part, because the teacher picks the demo presenter.

## Demo script (the same for every member)

1. Open the notebook downloaded from DVLC in Jupyter.
2. Restart the kernel and Run All.
3. While it runs, scroll and name the sections: description, loading and exploration, preprocessing, the four queries, main block.
4. Show one function with its header and one indicator markdown.
5. Open the dashboard and go through the four tabs.
6. If something fails: open the HTML export in `presentation/` (evidence that it works).

Each member does this script once alone, on their own computer, and once on the computer used on the day.

## Q&A preparation

- Gather the "Questions to prepare for the Q&A" of every step file into one list.
- Each member answers every question at least once, out loud, not only the questions of their own query.
- Prepare the questions on the method choices: why this algorithm, which other option, what are the limits.
- A good answer is short: what we did, why, and the limit.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Tell a story: start with a question ("what makes a great coffee?") and answer it with the four queries.
- Show one live interaction in the dashboard during the demo (a filter or a click on the map).
- Record a short video of the demo as a backup if the computer fails on the day.
- Write the speech of each slide in a `\note{...}` under its frame. Build a second PDF with the notes (`\setbeameroption{show only notes}`) to rehearse, without changing the slides shown to the class.
- Add backup slides after the conclusion (after `\appendix`), not shown in the talk, with the details the teacher may ask about in the Q&A (backtest table of query 3, DBSCAN and Ward results of query 4, the Apriori thresholds). They do not count in the 5 minutes.

## Done when

- [ ] `presentation/Ouabdesselam_slides.tex` and `presentation/figures/` committed, LaTeX build files ignored by git
- [ ] `latexmk -pdf Ouabdesselam_slides.tex` builds the slides with no error
- [ ] `presentation/Ouabdesselam_slides.pdf` committed, built from the last version of the source
- [ ] README updated (link to the slides, the `.tex` source and `figures/` in "Repository structure")
- [ ] Two full rehearsals with a timer (under 5 minutes)
- [ ] Every member has run the demo script alone
- [ ] Every member has answered the whole Q&A list
- [ ] Every member knows the date, time and room of the last lab session
- [ ] Changes made in many small commits (one slide or one fix per commit), not one big commit
