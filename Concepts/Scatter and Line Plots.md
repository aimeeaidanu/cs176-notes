---
tags:
  - cs176/concept
---

# Scatter and Line Plots

A **scatterplot** shows paired numeric observations as points. A **line plot** connects observations in the supplied order, so that order must have meaning.

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({"x": [3, 1, 2], "y": [9, 1, 4]})
fig, ax = plt.subplots()
ax.scatter(df["x"], df["y"], color="blue", marker="o", label="Observed")
ordered = df.sort_values("x")
ax.plot(ordered["x"], ordered["y"], label="Connected by x order")
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.legend()
plt.show()
```

Sorting the entire DataFrame preserves each x/y pair. Sorting x and y separately would invent different observations.

## Scatter versus line on the same pairs

The three pairs are `(3, 9)`, `(1, 1)`, `(2, 4)`. A scatter draws them wherever they fall, order-free. A line must follow a meaningful order, so you sort by x first.

| Draw order | Pairs used | What the reader sees |
| --- | --- | --- |
| Scatter (as supplied) | (3,9), (1,1), (2,4) | Three independent points; sequence does not matter |
| Line after `sort_values("x")` | (1,1), (2,4), (3,9) | A path rising left to right along x |

```mermaid
flowchart LR
    SUP["Supplied pairs<br/>x=[3,1,2], y=[9,1,4]"]
    SCAT["Scatter: plot points<br/>(3,9) (1,1) (2,4)<br/>order ignored"]
    SORT["sort_values('x')<br/>-> (1,1) (2,4) (3,9)"]
    LINE["Line: connect in x order<br/>(1,1) -> (2,4) -> (3,9)"]
    SUP --> SCAT
    SUP --> SORT --> LINE
```

Connecting the pairs in their supplied order would zig-zag from x=3 back to x=1, which is why a line needs a meaningful x order.

## Scatter options

| Option | Meaning |
| --- | --- |
| `x`, `y` | Paired coordinates, with equal lengths |
| `color="blue"` | A single color |
| `c=...` | Colors per point, or numeric values mapped to colors |
| `marker="o"`, `"*"`, `"X"`, `"^"` | Marker style for this scatter call |
| `label="Set 1"` | Legend entry, displayed after `ax.legend()` |

For several datasets, call `ax.scatter(...)` several times. Different marker shapes can help distinguish groups without relying entirely on color.

## What to inspect

Look for direction, curvature, clusters, gaps, spread, and unusual points. A strong correlation alone does not prove a straight-line pattern, nor does it establish causation. The [[Summary Statistics#Why plots still matter|Anscombe example]] makes the first limitation especially clear.

## How it connects

- [[Sorting and Renaming]] supplies meaningful line order.
- [[Matplotlib Figures and Axes]] puts multiple datasets in separate panels or the same Axes.
- [[Box Plots and Outliers]] explains why unusual points deserve investigation.
- [[Visualization Design]] helps choose meaningful scales.

## Lecture sources

[[Lecture Sources#Week 11 Part 1]] (slides 3–14).

Back to [[CS 176 - Start Here]].
