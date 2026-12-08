---
tags:
  - cs176/concept
---

# Summary Statistics

A summary statistic compresses many observations into a number. It helps describe a dataset, but can hide its shape and unusual points.

| Method | Meaning |
| --- | --- |
| `.count()` | Number of non-missing values |
| `.sum()` | Total |
| `.mean()` | Arithmetic average |
| `.median()` | Middle value after sorting, or average of the two middle values |
| `.std()` | Standard deviation, a measure of spread |
| `.min()`, `.max()` | Smallest and largest values |
| `.describe()` | Several summaries together |

```python
import pandas as pd

scores = pd.Series([70, 80, 90])
scores.mean()    # 80.0
scores.median()  # 80.0
scores.std()     # 10.0: pandas uses sample standard deviation, ddof=1
```

## What axis means in a reduction

For a DataFrame, `axis=0` reduces down rows and produces one result per column. `axis=1` reduces across columns and produces one result per row.

```python
# Assume exams contains only numeric exam columns.
exam_means = exams.mean(axis=0)
student_means = exams.mean(axis=1)
```

```mermaid
flowchart LR
    DF["DataFrame<br/>rows = students<br/>columns = exams"]
    A0["axis=0<br/>reduce down rows"]
    A1["axis=1<br/>reduce across columns"]
    R0["one result per column<br/>(exam means)"]
    R1["one result per row<br/>(student means)"]
    DF --> A0 --> R0
    DF --> A1 --> R1
```

`axis=0` collapses the rows, leaving one number for each exam column. `axis=1` collapses the columns, leaving one number for each student row.

Many numeric summaries skip missing values by default. A student's mean could therefore average fewer tests than you expect. Decide how to handle [[Missing Data]] first.

`df.describe()` normally summarizes numeric columns with count, mean, std, min, 25%, 50%, 75%, max. For text/category columns, `df.describe(include="all")` also reports entries such as `unique`, `top`, and `freq`.

## Why plots still matter

**Anscombe's quartet** contains four datasets with very similar means, variances, correlations, and regression lines, yet very different point patterns. One is roughly linear, one curved, and others depend strongly on unusual points. Matching statistics do not imply matching relationships.

## How it connects

- [[Grouping and Aggregation]] calculates these summaries separately for each category.
- [[Data Transformation]] uses mean and standard deviation to create z-scores.
- [[Box Plots and Outliers]] uses the median and quartiles to show spread.
- [[Scatter and Line Plots]] reveals patterns hidden by a summary.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 13–14), [[Lecture Sources#Week 10 Part 1]] (slides 6–9), [[Lecture Sources#Week 11 Part 1]] (slides 3–4), [[Lecture Sources#Week 13 Part 1]] (slides 23–24).

Back to [[CS 176 - Start Here]].
