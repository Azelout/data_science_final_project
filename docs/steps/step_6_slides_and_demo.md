# Step 6. Slides, demo and Q&A

## Weight in the grade

- Points: 8, the biggest part of the grade (40 %).
- Penalty at risk: -8 if one member is absent. The teacher picks the member who runs the demo just before it starts, and asks every member questions at the end.
- Effort: about 22 % of the remaining work, most of it in rehearsal, not in the design of the slides.

## The session

1. A 5-minute talk with slides (`presentation/Ouabdesselam_slides.pdf`).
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
- Any tool can make the slides (Google Slides, PowerPoint, LaTeX Beamer), as long as the result is a PDF named `Ouabdesselam_slides.pdf`.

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

## Done when

- [ ] `presentation/Ouabdesselam_slides.pdf` committed
- [ ] Two full rehearsals with a timer (under 5 minutes)
- [ ] Every member has run the demo script alone
- [ ] Every member has answered the whole Q&A list
- [ ] Every member knows the date, time and room of the last lab session
