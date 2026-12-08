---
tags:
  - cs176/concept
aliases:
  - "pd.cut"
  - "Categorical grades"
---

# Binning

Binning assigns numerical values to intervals, producing categories. It lets you ask how many observations are “Fail,” “Pass,” or another named range.

```python
import pandas as pd

scores = pd.Series([59, 60, 69, 70, 89, 89.2, 110, 111])
bins = [-1, 59, 69, 89, 110]
labels = ["Fail", "Pass", "Good", "Excellent"]
categories = pd.cut(scores, bins=bins, labels=labels)
counts = categories.value_counts(sort=False)
# Fail: 1, Pass: 2, Good: 2, Excellent: 2. The 111 is missing.
```

## Boundaries matter

By default, intervals are **open on the left and closed on the right**: `(a, b]` means `a < x <= b`.

| Interval | Category | Boundary examples |
| --- | --- | --- |
| `(-1, 59]` | Fail | 59 belongs here |
| `(59, 69]` | Pass | 60 and 69 belong here |
| `(69, 89]` | Good | 70 and 89 belong here |
| `(89, 110]` | Excellent | 89.2 and 110 belong here |

You need one fewer label than edges. Missing inputs and values outside the intervals become missing categories. The very first edge is excluded unless `include_lowest=True`.

## Number line to category

```mermaid
flowchart LR
    S59["59"] --> Fail["Fail<br/>(-1, 59]"]
    S60["60"] --> Pass["Pass<br/>(59, 69]"]
    S69["69"] --> Pass
    S70["70"] --> Good["Good<br/>(69, 89]"]
    S89["89"] --> Good
    S892["89.2"] --> Exc["Excellent<br/>(89, 110]"]
    S110["110"] --> Exc
    S111["111"] --> Miss["missing<br/>(out of range)"]
```

Because each interval is left-open and right-closed, an edge value lands in the interval that ends at it: 59 falls in Fail, 69 in Pass, 89 in Good, and 110 in Excellent. The 111 sits above the last edge, so it becomes missing.

For the lecture's letter grades, use `[0, 59, 69, 79, 89, 100, 110]` and `["F", "D", "C", "B", "A", "A+"]`. Add `include_lowest=True` if a score of exactly 0 should be included. These are the lecture's cutoffs; fractional grades follow the interval boundaries exactly, without automatic rounding.

## How it connects

- [[Data Transformation]] changes a numeric variable into a categorical one here.
- [[Histograms and Density Plots]] also uses intervals, but counts them to display a distribution rather than attaching a label to each row.
- [[Bar Charts]] can visualize `categories.value_counts(sort=False)`.
- [[Missing Data]] explains why out-of-range bins need attention.

## Lecture sources

[[Lecture Sources#Week 10 Part 1]] (slides 10–12).

Back to [[CS 176 - Start Here]].
