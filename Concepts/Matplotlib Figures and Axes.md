---
tags:
  - cs176/concept
aliases:
  - "Subplots"
  - "GridSpec"
---

# Matplotlib Figures and Axes

A **Figure** is the whole canvas. An **Axes** is one plotting area with data, labels, and scales. An **Axis** is an individual x- or y-axis. A **subplot** is an Axes placed in a layout grid.

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.scatter([1, 2, 3], [2, 4, 5], label="Measurements")
ax.set_title("Example relationship")
ax.set_xlabel("Input")
ax.set_ylabel("Output")
ax.set_xlim(0, 4)
ax.set_ylim(0, 6)
ax.legend()
fig.tight_layout()
plt.show()
```

This explicit `fig, ax` style makes it clear which plot you are changing. `plt.scatter(...)` draws on the current Axes; `ax.scatter(...)` names the Axes directly. You do not need a separate `plt.figure()` before `plt.subplots()`.

`%matplotlib inline` is optional IPython/Jupyter magic for displaying plots inside a notebook. It is not regular Python syntax and should be omitted from `.py` scripts.

## The object hierarchy

```mermaid
graph TD
    FIG["Figure (whole canvas)"]
    GRID["Subplot grid (rows x cols)"]
    AX1["Axes (one plotting area)"]
    AX2["Axes (another panel)"]
    XA["x-axis (Axis)"]
    YA["y-axis (Axis)"]
    ART["Data, title, labels, legend"]
    FIG --> GRID
    GRID --> AX1
    GRID --> AX2
    AX1 --> XA
    AX1 --> YA
    AX1 --> ART
```

One Figure holds the subplot grid; each cell is an Axes; each Axes owns its own x-axis and y-axis plus the plotted data and labels. Naming the Axes (`ax.scatter(...)`) makes clear which panel you are changing.

## Subplot arrays

```python
fig, axes = plt.subplots(2, 2, sharex=True, sharey=True)
for i in range(4):
    ax = axes[i // 2, i % 2]
    ax.scatter([1, 2, 3], [i + 1, i + 2, i + 3])
    ax.set_title(f"Set {i + 1}")
fig.suptitle("Four comparisons")
fig.tight_layout(rect=[0, 0, 1, 0.94])
plt.show()
```

- `plt.subplots()` returns one Axes.
- `plt.subplots(4, 1)` usually returns a one-dimensional Axes array, accessed as `axes[i]`.
- `plt.subplots(2, 2)` returns a two-dimensional array, accessed as `axes[row, col]`.
- `squeeze=False` keeps a two-dimensional array even for a one-row or one-column grid.

Sharing axes links their scales and helps fair comparisons. `figsize=(width, height)` sets figure dimensions in inches. `tight_layout()` adjusts spacing; the `rect` example reserves space for the overall title.

## Coordinated views with GridSpec

The final visualization slides place a scatterplot next to histograms of its x and y variables. The scatterplot shows a joint relationship; the histograms show each variable's distribution.

```python
# Assume x and y contain paired numeric observations.
fig = plt.figure(figsize=(6, 6))
grid = fig.add_gridspec(2, 2, width_ratios=[1, 4], height_ratios=[4, 1])
main = fig.add_subplot(grid[0, 1])
left = fig.add_subplot(grid[0, 0], sharey=main)
bottom = fig.add_subplot(grid[1, 1], sharex=main)
main.scatter(x, y)
left.hist(y, orientation="horizontal")
bottom.hist(x)
fig.tight_layout()
plt.show()
```

Matching the shared scales makes the views correspond. This is a layout example, not a new type of data analysis.

## How it connects

[[Scatter and Line Plots]], [[Histograms and Density Plots]], [[Bar Charts]], and [[Box Plots and Outliers]] use this same Figure/Axes structure. [[Visualization Design]] explains when shared scales and combined views help. Styles such as `plt.style.use("ggplot")` change appearance; they do not replace good chart choices.

## Lecture sources

[[Lecture Sources#Week 11 Part 1]] (slides 5–13, 20), [[Lecture Sources#Week 11 Part 2]] (slides 20–21), [[Lecture Sources#Week 12 Part 1]] (slides 10–12).

Back to [[CS 176 - Start Here]].
