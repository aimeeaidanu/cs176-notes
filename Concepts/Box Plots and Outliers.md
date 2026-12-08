---
tags:
  - cs176/concept
aliases:
  - "Quartiles"
  - "IQR"
  - "Violin plots"
---

# Box Plots and Outliers

A box plot summarizes a numeric distribution and helps compare groups. The box runs from the first quartile (Q1) to the third quartile (Q3), and the line inside marks the median (Q2). The box covers the middle half of the data.

## Reading the parts

| Part | Meaning |
| --- | --- |
| Q1 | 25th percentile |
| Median / Q2 | 50th percentile |
| Q3 | 75th percentile |
| IQR | `Q3 - Q1`, the middle-half spread |
| Lower fence | `Q1 - 1.5 * IQR` |
| Upper fence | `Q3 + 1.5 * IQR` |
| Whiskers, with the usual 1.5-IQR rule | Most extreme observed values inside the fences |
| Points beyond the whiskers | Potential outliers under this rule |

The theoretical fences need not equal observed values. Whiskers end at observations, and they are not necessarily the actual minimum and maximum. The central line is the **median**. A mean marker appears only if requested, such as `showmeans=True`.

## Worked lecture example

Sorted data: `5, 8, 10, 12, 14, 16, 18, 20, 38`.

Using the lecture's method, exclude the overall median when dividing an odd-sized dataset into lower and upper halves:

1. Median = 14.
2. Lower half is `[5, 8, 10, 12]`, so Q1 = `(8 + 10) / 2 = 9`.
3. Upper half is `[16, 18, 20, 38]`, so Q3 = `(18 + 20) / 2 = 19`.
4. IQR = 10. Fences are −6 and 34.
5. Whiskers end at 5 and 20. The value 38 is a potential outlier.

> [!important] Quartile conventions differ
> Pandas and Matplotlib typically use interpolated percentiles. For this same list, their default quartiles are Q1 = 10 and Q3 = 18, giving fences −2 and 30. The outlier remains 38 and whiskers still end at 5 and 20. Use the instructor's stated method for hand calculations and identify the software convention when comparing results.

The mathematical five-number summary is the actual minimum, Q1, median, Q3, and actual maximum. A default box plot separates extreme outliers from its whiskers. This explains the slides' loose use of “min” and “max.”

## Anatomy of the worked example

The diagram below maps each part of the box plot onto the worked numbers (lower half convention: Q1 = 9, median = 14, Q3 = 19, IQR = 10, fences −6 and 34).

```mermaid
flowchart LR
    LF["Lower fence<br/>Q1 - 1.5*IQR = -6"]
    LW["Lower whisker<br/>ends at 5"]
    Q1N["Q1 = 9"]
    MED["Median (Q2) = 14"]
    Q3N["Q3 = 19"]
    UW["Upper whisker<br/>ends at 20"]
    UF["Upper fence<br/>Q3 + 1.5*IQR = 34"]
    OUT["Outlier: 38<br/>beyond upper fence"]
    LF --> LW --> Q1N
    Q1N -->|IQR box = middle half| MED --> Q3N
    Q3N --> UW --> UF --> OUT
```

Read left to right along the number line. The box spans Q1 to Q3 and encloses the middle half. Whiskers reach the most extreme observations still inside the fences (5 and 20). The value 38 sits past the upper fence of 34, so it prints as a separate point.

| Element | Value | How it is found |
| --- | --- | --- |
| Lower whisker | 5 | Smallest observation `>=` lower fence |
| Q1 | 9 | 25th percentile (lower half) |
| Median / Q2 | 14 | Middle value |
| Q3 | 19 | 75th percentile (upper half) |
| Upper whisker | 20 | Largest observation `<=` upper fence |
| Lower fence | −6 | `Q1 - 1.5 * IQR` |
| Upper fence | 34 | `Q3 + 1.5 * IQR` |
| Outlier | 38 | Observation beyond a fence |

## Plot groups without reducing them to means

```python
# Assume iris has category and numeric petal-width columns.
import matplotlib.pyplot as plt

labels, measurements = [], []
for category, rows in iris.groupby("category"):
    labels.append(category)
    measurements.append(rows["petal-width"].dropna().to_numpy())
fig, ax = plt.subplots()
ax.boxplot(measurements)
ax.set_xticks(range(1, len(labels) + 1))
ax.set_xticklabels(labels)
ax.set_ylabel("Petal width (cm)")
plt.show()
```

Matplotlib calculates quartiles for `boxplot()`; you only need to calculate them yourself when constructing or interpreting the summary by hand.

A **violin plot** adds a density shape. Try `ax.violinplot(measurements, showmedians=True)` on a separate Axes and set the same category ticks. Width shows estimated density, not a box-plot quartile boundary.

## Investigating an outlier

An outlier can be a valid unusual observation, a sensor failure, or a transcription error. Investigate its origin before deciding whether to correct, retain, or remove it. The 1.5-IQR rule flags points for attention; it does not establish that they are wrong.

## How it connects

[[Grouping and Aggregation]] supplies each group's raw observations. [[Histograms and Density Plots]] shows distribution shape in more detail. [[Summary Statistics]] supplies quartiles and the median. [[Missing Data]] and [[Data Wrangling]] help handle the issues a plot reveals.

## Lecture sources

[[Lecture Sources#Week 11 Part 2]] (slides 15–19), [[Lecture Sources#Week 12 Part 1]] (slides 4–9, especially the hand calculation on slide 6).

Back to [[CS 176 - Start Here]].
