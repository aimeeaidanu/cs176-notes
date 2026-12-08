---
tags:
  - cs176/concept
aliases:
  - "KDE"
  - "Kernel density estimation"
  - "Bandwidth"
---

# Histograms and Density Plots

A histogram shows the distribution of one numeric variable by counting observations in intervals. A kernel density estimate (KDE) shows a smooth estimate of that distribution.

```python
import pandas as pd
import matplotlib.pyplot as plt

values = pd.Series([1, 1.2, 1.5, 2, 2.5, 3, 3.2, 4])
fig, axes = plt.subplots(2, 1, sharex=True)
axes[0].hist(values, bins=4)
axes[0].set_ylabel("Count")
values.plot.kde(ax=axes[1])
axes[1].set_ylabel("Density")
axes[1].set_xlabel("Measurement")
fig.tight_layout()
plt.show()
```

Pandas KDE plotting requires SciPy as well as Matplotlib. Remove missing numeric values before plotting with `.dropna()` when appropriate.

## Histogram choices

`bins=10` requests ten equal-width intervals. `bins=[0, 1, 2, 4]` supplies explicit edges. Different bin widths can make the same data look smoother or more irregular. Most histogram intervals are left-closed/right-open, with the last interval including its right endpoint. This differs from the default right-closed intervals of `pd.cut()`.

Counts answer “how many?” With `density=True`, each height is

$$\text{height}_i=\frac{\text{count}_i}{N\times\text{width}_i}.$$

The **sum of bar areas** is 1. The heights need not add to 1. For unequal bin widths, probability is represented by height times width.

## From values to bars

The eight values `1, 1.2, 1.5, 2, 2.5, 3, 3.2, 4` with `bins=4` split the range 1 to 4 into four equal intervals of width 0.75. Intervals are left-closed/right-open, with the last interval including its right endpoint.

| Bin (interval) | Values inside | Count |
| --- | --- | --- |
| [1, 1.75) | 1, 1.2, 1.5 | 3 |
| [1.75, 2.5) | 2 | 1 |
| [2.5, 3.25) | 2.5, 3, 3.2 | 3 |
| [3.25, 4] | 4 | 1 |

The counts total 8, matching the eight input values. Drawn as bars, the heights are:

```text
Count
  3 |  ###          ###
  2 |  ###          ###
  1 |  ###   ###    ###   ###
    +----------------------------
       [1,    [1.75, [2.5,  [3.25,
       1.75)  2.5)   3.25)  4]
```

With `density=True`, each height becomes `count / (N * width)` so the total shaded **area** sums to 1 rather than the heights.

## KDE and bandwidth

KDE places a small smooth kernel at each observation and combines them:

$$\widehat f_h(x)=\frac{1}{nh}\sum_{i=1}^{n} K\!\left(\frac{x-x_i}{h}\right).$$

`K` determines kernel shape, `h` controls width, and `n` is the number of observations. Smaller bandwidth shows more bumps and can exaggerate noise. Larger bandwidth smooths detail and can hide real structure. `values.plot.kde(bw_method=0.2)` provides a bandwidth factor in the Pandas/SciPy interface, rather than an absolute width in measurement units.

A density is not the probability of one exact value. The area over an interval represents probability under the estimated distribution.

## How it connects

- [[Binning]] also uses intervals but attaches category labels to observations.
- [[Bar Charts]] compares named categories instead of numeric intervals.
- [[Box Plots and Outliers]] offers a compact distribution summary; a histogram or KDE shows more shape.
- [[Matplotlib Figures and Axes]] supports aligned plots of multiple distributions.

## Lecture sources

[[Lecture Sources#Week 11 Part 1]] (slides 19–22), [[Lecture Sources#Week 11 Part 2]] (slides 6–9).

Back to [[CS 176 - Start Here]].
