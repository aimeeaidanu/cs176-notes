---
tags:
  - cs176/concept
aliases:
  - "Z-scores"
  - "Standardization"
  - "Scaling"
---

# Data Transformation

Transformation changes how a variable is represented: its units, scale, or categories. Apply it before summaries that require comparable measurements.

## Put scores on the same scale

```python
import pandas as pd

df = pd.DataFrame({"Test1": [40, 45], "Test2": [90, 80], "Final": [100, 90]})
df["Test1"] = (df["Test1"] / 50) * 100
df["Grade"] = df[["Test1", "Test2", "Final"]].mean(axis=1)
# Grades are 90.0 and 86.666...
```

40 out of 50 is 80%. Averaging 40 directly with percentage scores mixes scales. Taking the mean of the percentages gives each assessment equal weight; use a weighted formula if the grading rules assign different weights.

## Z-score standardization

$$z=\frac{x-\bar{x}}{s}$$

The z-score measures how many standard deviations a value lies above or below the mean. Negative means below average, 0 means at the mean, and positive means above average.

```python
scores = pd.Series([70, 80, 90])
mean = scores.mean()
sd = scores.std()
z = (scores - mean) / sd  # [-1, 0, 1]
```

### Before and after on `[70, 80, 90]`

With mean 80 and sample standard deviation 10, each value maps to its z-score:

| Original `x` | `x - mean` | z-score `(x - mean) / sd` |
| --- | --- | --- |
| 70 | -10 | -1 |
| 80 | 0 | 0 |
| 90 | 10 | 1 |

The transformed values are centered at 0 and measured in standard deviations.

Pandas uses sample standard deviation by default. If all valid values are identical, `sd` is zero and standardization by this formula is undefined. With too few observations, sample standard deviation can also be missing.

## Shifting and scaling

`df["Grade"] += 10` increases each grade and its mean by 10. It leaves standard deviation unchanged. Recomputing z-scores after shifting every value by the same constant gives the same z-scores.

The slides' example mean is about 67.21, so adding 10 gives about 77.21. To target exactly 77, add `77 - df["Grade"].mean()` instead.

## How it connects

- [[Lambda Functions and Mapping]] offers another way to express value transformations.
- [[Binning]] changes continuous measurements into categories.
- [[Summary Statistics]] supplies the mean and spread.
- [[Augmenting Data]] stores a transformation as a new column when you want to retain the original.

## Lecture sources

[[Lecture Sources#Week 10 Part 1]] (slides 5–9).

Back to [[CS 176 - Start Here]].
