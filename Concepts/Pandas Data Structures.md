---
tags:
  - cs176/concept
aliases:
  - "DataFrame"
  - "Series"
---

# Pandas Data Structures

A **Series** stores one labeled column. A **DataFrame** stores a table whose rows are observations and whose columns are variables. The **index** labels rows. A label can look like a row number without being its current position.

```python
import pandas as pd

df = pd.DataFrame({"Name": ["Ana", "Ben"], "Score": [80, 90]})
scores = df["Score"]       # Series
score_table = df[["Score"]]  # DataFrame, still two-dimensional
```

## Series versus DataFrame

```mermaid
flowchart LR
    subgraph Series["Series: one labeled column"]
        S0["index 0 -> 80"]
        S1["index 1 -> 90"]
    end
    subgraph DataFrame["DataFrame: table of columns"]
        D0["index 0 -> Name: Ana, Score: 80"]
        D1["index 1 -> Ben, Score: 90"]
    end
    Series -->|"df[[&quot;Score&quot;]] keeps 2D"| DataFrame
    DataFrame -->|"df[&quot;Score&quot;] selects 1 column"| Series
```

`df["Score"]` pulls out a single labeled column as a Series, while `df[["Score"]]` keeps the two-dimensional table shape. Both share the same index labels 0 and 1.

## Inspect before changing

| Expression | What it tells you |
| --- | --- |
| `df.head(5)`, `df.tail(5)` | First or last observations |
| `df.shape`, `len(df)` | `(rows, columns)` and number of rows |
| `df.columns`, `df.columns.tolist()` | Column labels, optionally as a list |
| `df.dtypes` | Type of each column |
| `df.describe()` | Numeric summary statistics by default |
| `pd.read_csv("file.csv")` | Read a CSV into a DataFrame |

A column named `"ID"` is ordinary data until you explicitly use `set_index("ID")`. Numeric identifiers such as ZIP codes are labels in meaning, even when stored as numbers. Their mean usually has no useful interpretation.

## How it connects

- [[Indexing and Alignment]] explains why the index matters during selection and combination.
- [[Summary Statistics]] describes the summaries available after loading a table.
- [[MultiIndex]] uses several labels together to identify a row. The table remains two-dimensional.

> [!note] Older terminology
> Your Week 7 notes mention `Panel`. Pandas removed this old container. Use DataFrames and MultiIndex for these lectures.

## Lecture sources

Foundation: [[W7P2 - Intro to Pandas]]. Reinforced in [[Lecture Sources#Week 9 Part 1]] (slides 4–14).

Back to [[CS 176 - Start Here]].
