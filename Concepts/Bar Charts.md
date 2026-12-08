---
tags:
  - cs176/concept
---

# Bar Charts

A bar chart compares a measurement across categories. The measurement might be a count, sum, or mean, so define it before plotting.

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({"Group": ["A", "A", "B", "B"],
                   "Score": [70, 90, 80, 100], "Practice": [60, 80, 75, 85]})
means = df.groupby("Group")[["Score", "Practice"]].mean()
fig, ax = plt.subplots()
ax.bar(means.index, means["Score"])
ax.set_ylabel("Mean score")
plt.show()
```

`ax.bar(x, height, width=0.8, bottom=None, color=...)` draws vertical bars. `x` supplies category positions or names, and `height` supplies the measurements.

## From group means to bar heights

The raw rows reduce to one mean per group through `groupby`, and those means become bar heights.

| Group | Score values | Practice values | Mean Score | Mean Practice |
| --- | --- | --- | --- | --- |
| A | 70, 90 | 60, 80 | 80 | 70 |
| B | 80, 100 | 75, 85 | 90 | 80 |

Those four means plot as grouped bars (two measurements side by side within each category):

```text
Mean points
 90 |              ##
 80 |  ##          ##  **
 70 |  ##  **      ##  **
    +--------------------------
        A (Score ##, Practice **)
        B (Score ##, Practice **)
```

## Stacked versus grouped

**Stacked bars** place components on top of each other. `bottom` gives the starting height:

```python
fig, ax = plt.subplots()
ax.bar(["A", "B"], [30, 40], label="Completed")
ax.bar(["A", "B"], [10, 20], bottom=[30, 40], label="Remaining")
ax.set_ylabel("Number of tasks")
ax.legend()
plt.show()
```

Totals are 40 and 60. Stacking makes sense when the components add to a meaningful total. Upper segments lack a common baseline, which makes precise comparisons harder.

**Grouped bars** put measurements side by side. They share a zero baseline and make comparisons between measurements easier.

Using the stacked example (`Completed` 30 and 40, `Remaining` 10 and 20):

| Layout | Category A | Category B | Baseline for upper part |
| --- | --- | --- | --- |
| Stacked | Completed 30 then Remaining on top, total 40 | Completed 40 then Remaining on top, total 60 | Moves with the segment below it |
| Grouped | Completed 30 and Remaining 10 side by side | Completed 40 and Remaining 20 side by side | Shared zero for every bar |

```text
Stacked (totals 40 / 60)      Grouped (shared zero baseline)
 60 |         rr               60 |
 40 | rr      cc               40 |         cc
 30 | cc      cc               30 | cc      cc
    | cc      cc               20 | cc   rr cc
    +-----------                  | cc   rr cc   rr
      A       B                   +-------------------
  cc=Completed rr=Remaining         A            B
```

```python
import numpy as np

positions = np.arange(len(means))
width = 0.35
fig, ax = plt.subplots()
ax.bar(positions - width/2, means["Score"], width, label="Score")
ax.bar(positions + width/2, means["Practice"], width, label="Practice")
ax.set_xticks(positions)
ax.set_xticklabels(means.index)
ax.set_ylabel("Mean points")
ax.legend()
plt.show()
```

For the lecture's four measurements, offsets `-3*w/2`, `-w/2`, `+w/2`, `+3*w/2` center a four-bar group around each category position.

## How it connects

- [[Grouping and Aggregation]] computes the category measurements.
- [[Histograms and Density Plots]] displays numeric distributions, which answer a different question.
- [[Visualization Design]] explains why bars normally need a zero baseline and why stacking can obscure comparisons.
- [[Choosing a Plot]] helps choose a bar chart only when categories are the right comparison.

## Lecture sources

[[Lecture Sources#Week 11 Part 1]] (slides 23–25), [[Lecture Sources#Week 11 Part 2]] (slides 10–14).

Back to [[CS 176 - Start Here]].
