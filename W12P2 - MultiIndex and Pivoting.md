---
tags:
  - cs176/lecture
---

# W12P2 - MultiIndex and Pivoting

[[CS 176 - Start Here|Course map]] · [[CS 176 - Practice Questions|Practice]]

This lecture connects row identity, joins, and table shape. It builds on [[W10P2 - Merging]] and [[Indexing and Alignment]]. Sources: [[Lecture Sources#Week 12 Part 2]].

## Concept guide

| Topic | Explanation |
| --- | --- |
| Several identifying dimensions | [[MultiIndex]] |
| Partial/full tuple selection and slice(None) | [[MultiIndex#Selecting rows]] |
| Combining tables with the same identifying levels | [[Merging and Joins]], [[MultiIndex#Joining and returning to columns]] |
| Long and wide layouts | [[Pivoting and Reshaping]] |
| Multiple measurements in a pivot | [[MultiIndex#MultiIndex columns]] |
| Pivot tables as summaries | [[Pivoting and Reshaping#pivot_table also aggregates]], [[Grouping and Aggregation]] |

## One example to hold the ideas together

```python
import pandas as pd

pop = pd.DataFrame({"State": ["Texas", "Texas", "Indiana", "Indiana"],
                    "Year": [2000, 2010, 2000, 2010],
                    "Total": [20, 25, 6, 7]})
indexed = pop.set_index(["State", "Year"]).sort_index()
texas_2010 = indexed.loc[("Texas", 2010), "Total"]  # 25
year_2010 = indexed.loc[(slice(None), 2010), :]
flat = indexed.reset_index()
wide = flat.pivot(index="Year", columns="State", values="Total")
average_by_state = flat.pivot_table(index="State", values="Total", aggfunc="mean")
```

These numbers are invented for explanation, not the actual population counts. `indexed` changes how we identify rows. `wide` rearranges existing measurements. `average_by_state` summarizes measurements across years. These are different operations even though all can create useful indexes.

`pivot()` requires one value per intended row/column pair. `pivot_table()` can aggregate repeated pairs. Neither an index nor a pivot should hide uncertainty about what each observation means.

For the complete course workflow, see [[Worked Example - Student Scores]].
