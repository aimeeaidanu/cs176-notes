---
tags:
  - cs176/concept
aliases:
  - "loc and iloc"
  - "Pandas index alignment"
---

# Indexing and Alignment

**Position** means where an item currently sits. **Label** means the name attached to it. Pandas keeps these separate.

```python
import pandas as pd

df = pd.DataFrame({"Score": [80, 90, 70]}, index=[10, 20, 30])
df.loc[20, "Score"]       # 90: row label 20
df.iloc[1, 0]             # 90: second row, first column
df.loc[10:20, "Score"]    # labels 10 AND 20
df.iloc[0:2, 0]           # positions 0 AND 1, excludes position 2
```

## loc and iloc

| | `.loc[rows, columns]` | `.iloc[rows, columns]` |
| --- | --- | --- |
| Select by | Labels or a Boolean mask | Integer positions |
| Slice endpoint | Included for label slices | Excluded |
| Several columns | `df.loc[:, ["A", "B"]]` | `df.iloc[:, [0, 1]]` |
| One column | `df.loc[:, "A"]` | `df.iloc[:, 0]` |

`.loc` accepts a single label, list, label slice, or appropriate Boolean selector. It is more flexible than the slide's description of column lists suggests. Label slicing is easiest to reason about on a sorted index.

## Alignment

Pandas often matches **labels**, rather than blindly pairing values by their current positions. A Series assigned to a column aligns by row labels. A plain list assigns by position and must match the row count.

```python
s = pd.Series([900, 800], index=[20, 10])
df["Extra"] = s  # label 10 gets 800, label 20 gets 900, label 30 gets NaN
```

Sorting rows usually preserves their labels. `.iloc[0]` may change after sorting, while `.loc[10]` still refers to label 10.

Series → aligns by index label.
- `df["Extra"] = pd.Series([900, 800], index=[20, 10])`
List → assigns by row position.
- `df["Extra"] = [900, 800, 700]`

### Series assignment aligns on labels, before and after

`df` has rows labeled 10, 20, 30. Assigning `pd.Series([900, 800], index=[20, 10])` matches on those labels, not on write order.

**df before**

| index | Score |
| --- | --- |
| 10 | 80 |
| 20 | 90 |
| 30 | 70 |

**assigned Series**

| index | value |
| --- | --- |
| 20 | 900 |
| 10 | 800 |

**df after `df["Extra"] = s`**

| index | Score | Extra |
| --- | --- | --- |
| 10 | 80 | 800 |
| 20 | 90 | 900 |
| 30 | 70 | NaN |

Label 10 receives 800 and label 20 receives 900 because alignment follows the index. Label 30 has no match in the Series, so its `Extra` is NaN. A plain list like `[900, 800, 700]` would instead fill by position: 900 to the first row, 800 to the second, 700 to the third. This is the same label-matching rule that [[Concatenation]] uses for `axis=1`.

## How it connects

- [[Selecting and Filtering Data]] builds selectors for `.loc`.
- [[Concatenation]] with `axis=1` aligns rows by this index.
- [[Merging and Joins]] can match explicit key columns instead.
- [[MultiIndex]] extends labels to tuples such as `("Texas", 2010)`.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 4–6), [[Lecture Sources#Week 10 Part 1]] (slides 19–21), [[Lecture Sources#Week 12 Part 2]] (slides 5–9).

Back to [[CS 176 - Start Here]].
