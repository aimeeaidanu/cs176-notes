---
tags:
  - cs176/concept
aliases:
  - "NaN"
  - "Missing values"
  - "Sentinel values"
---

# Missing Data

A missing value means information is unavailable. It does not automatically mean zero. Pandas can represent missing data with `NaN`, `pd.NA`, `NaT`, or `None`, depending on the type of data.

## Detect missing values

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({"Score": [80, np.nan, 0], "ID": [1, 2, 3]})
mask = df["Score"].isna()      # [False, True, False]
missing_rows = df.loc[mask]
counts = df.isna().sum()      # missing cells per column
row_counts = df.isna().sum(axis=1)  # missing cells per row
```

`isnull()` and `isna()` are equivalent. Use these methods instead of `== np.nan`. A real score of 0 remains a valid value.

## Convert special codes before filling

A dataset might encode unavailable measurements as `-999` or the literal string `"None"`. `replace()` changes specified values. `fillna()` changes recognized missing entries.

```python
weather = pd.DataFrame({"Temperature": [0, -999, 15],
                        "Weather": ["Clear", 0, "Rain"]})
weather = weather.replace({"Temperature": [-999, "None"],
                           "Weather": 0}, np.nan)
```

This preserves the valid temperature of 0 while treating 0 in `Weather` as a missing code. A literal string such as `"N/A"` created after loading is still text unless you explicitly convert it. CSV parsing may recognize particular missing strings on input.

## Choose a policy

| Situation | Possible response |
| --- | --- |
| True value can be recovered | Correct that specific cell |
| Missing exam counts as no submission under the grading rules | Fill the exam with 0 |
| Neighboring time measurements give a reasonable estimate | [[Filling and Interpolation]] |
| A value has no defensible estimate | Keep it missing or drop the observation |

## Choosing a policy, visualized

```mermaid
flowchart TD
    Start["Detect missing value"]
    Q1{"True value recoverable?"}
    Q2{"No submission under grading rules?"}
    Q3{"Neighbors give an estimate?"}
    A1["Correct that specific cell"]
    A2["Fill the exam with 0"]
    A3["Interpolate (see Filling and Interpolation)"]
    A4["Keep missing or drop the observation"]
    Start --> Q1
    Q1 -->|yes| A1
    Q1 -->|no| Q2
    Q2 -->|yes| A2
    Q2 -->|no| Q3
    Q3 -->|yes| A3
    Q3 -->|no| A4
```

Each decision matches a row of the policy table above. Interpolation is detailed in [[Filling and Interpolation]].

```python
usable = df.dropna(subset=["Score"])  # require Score
all_present = df.dropna()             # require every column
not_empty = df.dropna(how="all")      # remove entirely missing rows
enough = df.dropna(thresh=2)          # require at least 2 non-missing cells
```

Dropping is a choice with consequences: you lose observations and might change the composition of the dataset.

## How it connects

- [[Summary Statistics]] often skips missing values, which can change denominators.
- [[Merging and Joins]] and [[Pivoting and Reshaping]] can introduce missing entries for absent matches.
- [[Histograms and Density Plots]] and [[Box Plots and Outliers]] should use valid numeric measurements.

## Lecture sources

[[Lecture Sources#Week 9 Part 2]] (slides 10–26), [[Lecture Sources#Week 10 Part 1]] (slides 3–4).

Back to [[CS 176 - Start Here]].
