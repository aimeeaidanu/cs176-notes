---
tags:
  - cs176/concept
---

# Augmenting Data

Augmenting adds observations (rows) or variables (columns). Calculating a new variable from existing measurements is also augmentation.

```python
import pandas as pd
from datetime import datetime

houses = pd.DataFrame({"Price": [250000, 180000],
                       "Area": [2000, 1500], "Year": [2000, 2010]})
houses["Sold"] = "NO"              # constant for all rows
houses["Sold"] = ["YES", "NO"]     # one value per row
houses["Price per sqft"] = houses["Price"] / houses["Area"]
houses["Age"] = datetime.now().year - houses["Year"]
```

Use `/` for an ordinary ratio. The Week 9 example uses `//`, which floors the quotient and discards its fractional part.

## Adding rows

```python
df = pd.DataFrame({"Name": ["Ana"], "Score": [80]})
df.loc[1] = ["Ben", 90]  # appends because label 1 is new
new_rows = pd.DataFrame({"Name": ["Cam"], "Score": [85]})
df = pd.concat([df, new_rows], ignore_index=True)
```

`.loc[label] = ...` replaces the row if that label already exists. A new row's values must match the intended column order. A Series representing a row can be converted with `row.to_frame().T` before concatenating.

> [!note] Current Pandas
> `DataFrame.append()` in the slides was removed in Pandas 2.0. Use `pd.concat()` for the same task.

## Removing variables

`del df["Score"]` modifies the original. `smaller = df.drop(columns=["Score"])` returns a table without the column. Keeping a selected copy can be useful when you still need the original data.

## Ways to augment, at a glance

| Goal | Operation | When it applies |
| --- | --- | --- |
| Add one column, same value | `houses["Sold"] = "NO"` | A constant for every row |
| Add one column, per-row values | `houses["Sold"] = ["YES", "NO"]` | One value per row, in row order |
| Add a computed column | `houses["Price per sqft"] = houses["Price"] / houses["Area"]` | New variable derived from existing columns |
| Add one row | `df.loc[1] = ["Ben", 90]` | Label 1 is new, so the row is appended |
| Add a batch of rows | `pd.concat([df, new_rows], ignore_index=True)` | See [[Concatenation]] for stacking many rows |
| Add columns by matching an ID | `pd.merge(...)` | See [[Merging and Joins]] for key-based joins |

```mermaid
flowchart TD
    Q{"Add rows or columns?"}
    Q -->|columns| C{"How many?"}
    Q -->|rows| R{"How many?"}
    C -->|one| C1["df[col] = value, list, or formula"]
    C -->|match by ID| C2["merge, see Merging and Joins"]
    R -->|one| R1["df.loc[new label] = values"]
    R -->|a batch| R2["pd.concat, see Concatenation"]
```

Reach for a single assignment when the addition is small and the alignment is obvious, and reach for [[Concatenation]] or [[Merging and Joins]] when you are combining whole tables.

## How it connects

- [[Concatenation]] combines larger batches of rows or aligned columns.
- [[Merging and Joins]] adds information by matching identifying keys.
- [[Indexing and Alignment]] explains why a Series assigned as a column behaves differently from a list.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 18–25), [[Lecture Sources#Week 10 Part 1]] (slides 13–21).

Back to [[CS 176 - Start Here]].
