---
tags:
  - cs176/concept
aliases:
  - "Forward fill"
  - "Backward fill"
  - "Time interpolation"
---

# Filling and Interpolation

Filling supplies a replacement for a missing entry. The method should match what the observations mean and how they are ordered.

| Method | Idea | Limitation |
| --- | --- | --- |
| `.fillna(0)` | Use a constant | Zero must make sense for the variable |
| `.fillna({"Score": 0, "Status": "Unknown"})` | Different defaults per column | Defaults still need justification |
| `.ffill()` | Carry the last available value forward | Requires a meaningful order; beginning gaps can remain |
| `.bfill()` | Use the next available value | Ending gaps can remain |
| `.interpolate()` | Estimate along a line, treating row positions as equally spaced | Row spacing may differ from time spacing |
| `.interpolate(method="time")` | Estimate using elapsed time | Requires a suitable datetime index |

```python
import pandas as pd
import numpy as np

s = pd.Series([10, np.nan, np.nan, 40])
s.ffill().tolist()        # [10, 10, 10, 40]
s.bfill().tolist()        # [10, 40, 40, 40]
s.interpolate().tolist() # [10, 20, 30, 40]
```

### Before and after on `[10, NaN, NaN, 40]`

| Position | Original | `.ffill()` | `.bfill()` | `.interpolate()` |
| --- | --- | --- | --- | --- |
| 0 | 10 | 10 | 10 | 10 |
| 1 | NaN | 10 | 40 | 20 |
| 2 | NaN | 10 | 40 | 30 |
| 3 | 40 | 40 | 40 | 40 |

`ffill` carries the last known 10 forward, `bfill` pulls the next known 40 backward, and `interpolate` places evenly spaced steps between 10 and 40.

## Position versus elapsed time

```python
temps = pd.Series([10, np.nan, 40],
    index=pd.to_datetime(["2020-03-01", "2020-03-02", "2020-03-04"]))
temps.interpolate().iloc[1]              # 25: halfway by row position
temps.interpolate(method="time").iloc[1] # 20: one third of the elapsed time
```

The linear estimate between known points is

$$y(t)=y_0+\frac{t-t_0}{t_1-t_0}(y_1-y_0).$$

For a CSV, prepare the index first:

```python
weather = pd.read_csv("weather.csv", parse_dates=["Date"])
weather = weather.set_index("Date").sort_index()
weather["Temperature"] = weather["Temperature"].interpolate(method="time")
```

Restrict interpolation to numeric measurements. Text categories such as `Weather` do not have a meaningful linear midpoint.

## axis and limit

For a DataFrame, `.ffill(axis=0)` carries values down each column, while `axis=1` carries values across a row. Filling across unrelated variables can make little sense. With `.ffill(limit=1)`, at most one consecutive missing entry after each known value gets filled. `fillna(value=..., limit=N)` uses a different limit rule: a total count along the axis.

> [!note] Current Pandas
> Use `.ffill()` and `.bfill()` rather than the older slide syntax `fillna(method="ffill")` or `fillna(method="bfill")`.

## How it connects

[[Indexing and Alignment]] explains datetime labels. [[Missing Data]] helps decide whether filling is justified. [[Scatter and Line Plots]] can help you inspect whether a straight-line estimate is plausible.

## Lecture sources

[[Lecture Sources#Week 9 Part 2]] (slides 19–25), [[Lecture Sources#Week 10 Part 1]] (slide 3).

Back to [[CS 176 - Start Here]].
