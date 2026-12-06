# Step 3b. Frequent patterns (Apriori)

## Weight in the grade

- Points: 2.
- Penalties at risk: -2 for each indicator without markdown (support, confidence and lift are three indicators), -2 for a function without header.
- Effort: about 12 % of the remaining work. Most of the time goes into the transformation (building the items) and the explanation of the three measures.

## Question answered

Which combinations of origin and production choices go together with a quality class? For example "country = Ethiopia and processing = Natural" leads to "class = Exemplary" in X % of the cases, Y times more often than for a random lot.

## Notebook section

`### 3.5 Query 2. Frequent patterns (Apriori)`. This is the transformation and mining steps of KDD, say it in the markdown.

## Transformation (from columns to items)

Each lot becomes a "basket" of items written `column=value`.

| Attribute | Item example | Rule |
|---|---|---|
| Country | `country=Ethiopia` | countries with fewer than 10 lots become `country=Other` |
| Variety | `variety=Caturra` | the 8 most frequent varieties, the rest becomes `variety=Other` (the dataset already has an "Other" value) |
| Processing method | `processing=Natural` | short names for the 5 methods |
| Altitude band | `altitude=1000-1500 m` | 3 bands: below 1000 m, 1000 to 1500 m, above 1500 m (only 14 lots are above 2000 m, too few for a band of their own) |
| Quality class | `class=Exemplary` | the 3 classes of step 2 |

- A missing value gives no item (`pd.get_dummies` ignores NaN by default). So "variety missing" can never be a pattern.
- `color` is not used, because its missing values depend on the grading year (see step 2).
- Fixed bands are easier to explain than quantiles. Write the band limits and the number of lots in each band in the markdown.

## Functions to write

| Function | Input | Output | Role |
|---|---|---|---|
| `add_altitude_band(df)` | cleaned DataFrame | DataFrame with `altitude_band` | `pd.cut` with the 3 bands |
| `build_items(df, min_lots=10, top_varieties=8)` | cleaned DataFrame | one-hot DataFrame of booleans, one column per item | groups rare values into "Other", then `pd.get_dummies(..., prefix_sep="=")` |
| `mine_quality_rules(items, min_support=0.02, min_confidence=0.3)` | one-hot DataFrame, thresholds | table of rules | `apriori(items, min_support, use_colnames=True, max_len=3)`, then `association_rules(itemsets, metric="confidence", min_threshold=min_confidence, num_itemsets=len(items))` (the current mlxtend API needs `num_itemsets`). Keep only the rules whose consequent is exactly one `class=` item and whose antecedent has no `class=` item. Sort by lift. |
| `format_rules(rules)` | table of rules | readable table | turns the frozensets into text (`country=Ethiopia + processing=Natural`), rounds support, confidence and lift, adds the number of lots (support x number of lots) |
| `plot_rules(rules, top_n=15)` | readable table | Plotly figure | bar chart of the top rules by lift, colored by class, or a scatter plot (x support, y confidence, size lift, color class) |

## Choosing the thresholds

> Result of the run: `min_support=0.02` and `min_confidence=0.3` give no rule toward Exemplary (Ethiopia has 25 Exemplary lots, a support of 0.019, and a confidence of 0.3 needs a lift of 3.7 for a class of 8.1 %). The notebook uses `min_support=0.01`, `min_confidence=0.1` and keeps the strong rules with `lift >= 1.2`. The table of `compare_thresholds` shows the numbers.

- Exemplary is about 8 % of the lots. With `min_support=0.02`, a rule needs at least about 26 lots, so rules about Exemplary can still appear. With 0.05 they disappear.
- Try 2 or 3 values and write in the markdown how many rules each one gives. Keep the one that gives a readable number of rules (10 to 40).
- `max_len=3` keeps rules short (2 conditions and the class), which is easier to read and to explain.

## Indicators to describe in markdown

Explain each one with a formula in words and an example with coffee.

| Indicator | How it is calculated | How to read it |
|---|---|---|
| Support | lots that have all the items of the rule / all lots | how common the pattern is. 0.03 means 3 % of the lots |
| Confidence | lots with the conditions and the class / lots with the conditions | among the lots with these conditions, the share that has this class |
| Lift | confidence / share of the class in all lots | above 1, the conditions make the class more likely than average. 1 means no link. Below 1, less likely |
| Number of lots | support x number of lots | a rule on 25 lots is weaker than a rule on 200 |

## Interpretation (after the run)

- Rules toward Specialty have a high confidence but a lift close to 1, because 80 % of all lots are Specialty anyway. Show this as an example of why lift matters.
- The interesting rules are toward Exemplary and Commercial, with a lift well above 1. Write the 3 to 5 strongest ones with their numbers.
- Link the rules with query 3a (same countries come back), so the slides tell one story.
- A rule is an association, not a cause. And the samples are not random (producers choose what they send).

## Pitfalls

- Rules with `class=` on the left side are noise for our question. Filter them.
- The rules table has frozensets that show badly in Dash. Convert them to text in `format_rules`.
- mlxtend may warn about a division by zero for some measures. It does not affect support, confidence and lift.

## Going further

The plan above is the minimum. The PDF says the grade depends on creativity, so go as far as the time allows once the minimum is done. These are ideas, not limits: any other idea is welcome if every member can explain it.

- Add sensory items (for example `acidity=high` for the top quarter of acidity) to find which taste profiles go with each origin.
- Mine the rules on two periods (2010 to 2013 and 2014 to 2018) and compare them, to see if the patterns change over time.
- Run FP-Growth too, check that it gives the same itemsets and compare the run time.
- A network graph of the rules (items as nodes, rules as arrows, width as lift).

## Done when

- [x] Item table, rules table and one figure in the notebook
- [x] Markdown with the transformation, the thresholds and the three measures, then the interpretation with numbers from the output
- [x] Ruff clean, full run OK
- [x] Changes made in many small commits (one function, one chart or one markdown cell per commit), not one big commit

## Other options to mention if asked

- FP-Growth (`fpgrowth` in mlxtend) gives the same itemsets faster. With 1300 lots the speed does not matter, and Apriori is easier to explain (it grows itemsets one item at a time and drops the rare ones).
- A decision tree would also predict the class, but it gives a model, not a list of patterns with their support.

## Questions to prepare for the Q&A

- Explain support, confidence and lift on one of your rules.
- Why is a rule with 95 % confidence not interesting here?
- Why this minimum support? What happens if you take 0.05?
- Why did you not use `color`?
- How does Apriori avoid testing every combination? (If an itemset is rare, every larger itemset that contains it is also rare.)
