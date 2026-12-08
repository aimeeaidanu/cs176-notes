---
tags:
  - cs176/lecture
---

# W13P1 - Stacking and Grouping

[[CS 176 - Start Here|Course map]] · [[CS 176 - Practice Questions|Practice]]

This lecture continues [[W12P2 - MultiIndex and Pivoting]]. It connects reshaping hierarchical indexes with summarizing repeated observations. Sources: [[Lecture Sources#Week 13 Part 1]]. The deck's title is “Multi Index.”

## Concept guide

| Slides | Topic | Explanation |
| --- | --- | --- |
| 4 | Logged stock observations and a Symbol-by-Date pivot | [[Pivoting and Reshaping#pivot reshapes unique pairs]] |
| 5–7 | Pivot-table parameters and average closing prices | [[Pivoting and Reshaping#pivot_table also aggregates]] |
| 8–10 | Moving index levels between rows and columns; stack parameters | [[Stacking and Unstacking]] |
| 11–12 | Weather observations, hierarchical columns, and row identity | [[MultiIndex]], [[Stacking and Unstacking#Weather example]] |
| 13–15 | Default stack, selecting a level, and fully stacking to a Series | [[Stacking and Unstacking#Choosing a level]] |
| 16–18 | Unstack parameters, reversing a stack, and return types | [[Stacking and Unstacking#Unstacking and missing combinations]] |
| 19–20 | Keeping observations versus summarizing; split/apply/combine | [[Grouping and Aggregation#Split apply combine]] |
| 21–22 | GroupBy objects, as_index, iteration, get_group, and date parsing | [[Grouping and Aggregation#Iteration and selecting a group]] |
| 23–24 | Per-group max, mean, describe, display precision, and reshaping summaries | [[Grouping and Aggregation#Grouped summaries and describe]], [[Summary Statistics]] |
| 25–27 | Group sizes, repeated daily records, multiple keys, and tuple iteration | [[Grouping and Aggregation#Grouping by multiple columns]] |

Slides 1–3 are the title and historical course announcements, rather than concept material.

## Which operation answers the question?

- Rearrange unique observations into a comparison table: `pivot()`.
- Move an existing column or row index level: `stack()` or `unstack()`.
- Keep each group's individual observations: iterate over `groupby()` or use `get_group()`.
- Produce summary values for groups: apply a reduction to `groupby()`, or use `pivot_table()` when a wide summary is useful.

Reshaping preserves measurements; aggregation can combine many observations into fewer values. Multiple stock prices for one Symbol/Date pair need a chosen aggregation before they can occupy one pivot cell.

See [[Lecture Sources#Clarifications that matter]] for current-Pandas differences and corrections to the slide examples.
