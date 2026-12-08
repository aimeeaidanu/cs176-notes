---
tags:
  - cs176/concept
aliases:
  - "groupby"
  - "Split apply combine"
---

# Grouping and Aggregation

`groupby()` splits rows by category. An aggregation then summarizes each group. This is the link between detailed records and a chart with one value per category.

```python
import pandas as pd

iris = pd.DataFrame({"category": ["setosa", "setosa", "versicolor"],
                     "petal-length": [1.4, 1.6, 4.2]})
groups = iris.groupby("category")      # DataFrameGroupBy, not a DataFrame
means = groups["petal-length"].mean()  # Series: setosa 1.5, versicolor 4.2
```

## What object do I get back?

| Expression | Result |
| --- | --- |
| `df.groupby("Category")` | DataFrameGroupBy object |
| `df.groupby("Category")["Score"]` | SeriesGroupBy object |
| `df.groupby("Category")["Score"].mean()` | Series, indexed by category |
| `df.groupby("Category")[["Score"]].mean()` | DataFrame, indexed by category |
| `df.groupby("Category", as_index=False)["Score"].mean()` | DataFrame with category as an ordinary column |

The `.mean()` result is **no longer a GroupBy object**. This distinction corrects the statement in the original visualization note.

## Other summaries and multiple keys

```python
summary = iris.groupby("category")["petal-length"].agg(["mean", "min", "max", "count"])
# With suitable columns in df:
# df.groupby(["Section", "Exam"])["Score"].mean()
```

`.count()` counts non-missing values in the selected column. `.size()` counts rows. Grouping by multiple keys usually produces a [[MultiIndex]] on the result. Grouping keys that are missing are excluded by default unless you use `dropna=False`.

## Split apply combine

1. **Split:** collect rows with the same grouping key.
2. **Apply:** perform an operation within each group, such as a sum or mean.
3. **Combine:** collect the results into one output.

In the lecture's example, A has values 0, 5, 10; B has 5, 10, 15; C has 10, 15, 20. Grouped sums are A: 15, B: 30, C: 45. Grouping alone keeps the observations available; a reduction creates the summaries.

## Split apply combine, visualized

```mermaid
flowchart LR
    T["Input rows<br/>A:0, A:5, A:10<br/>B:5, B:10, B:15<br/>C:10, C:15, C:20"]
    GA["Group A<br/>0, 5, 10"]
    GB["Group B<br/>5, 10, 15"]
    GC["Group C<br/>10, 15, 20"]
    SA["sum = 15"]
    SB["sum = 30"]
    SC["sum = 45"]
    R["Result<br/>A: 15<br/>B: 30<br/>C: 45"]
    T -->|split| GA
    T -->|split| GB
    T -->|split| GC
    GA -->|apply sum| SA
    GB -->|apply sum| SB
    GC -->|apply sum| SC
    SA -->|combine| R
    SB -->|combine| R
    SC -->|combine| R
```

The split stage sorts rows into one box per key, the apply stage reduces each box to a single number, and the combine stage collects those numbers into one indexed result.

## Iteration and selecting a group

```python
for category, category_data in iris.groupby("category"):
    print(category, category_data["petal-length"].tolist())
```

Each iteration gives a group label and that group's DataFrame. This is useful for [[Box Plots and Outliers]], which needs the observations rather than just their means.

`groups.get_group("setosa")` retrieves the original rows for one group. Group labels become the index of aggregated output by default; `as_index=False` keeps them in ordinary columns.

## Grouped summaries and describe

For stock data with Symbol, Date, Close, and Volume columns:

```python
# stocks = pd.read_csv("stocks.csv", parse_dates=["Date"])
# grouped = stocks.groupby("Symbol")
# maximums = grouped[["Close", "Volume"]].max()
# averages = grouped[["Close", "Volume"]].mean()
# description = grouped[["Close", "Volume"]].describe()
# tall_description = description.stack()
# pd.set_option("display.precision", 2)
```

Select the measurements explicitly when averaging. The slides' assumption that `.mean()` automatically excludes dates is version-dependent; modern Pandas can average datetime columns. `parse_dates` converts dates to datetime values rather than leaving them as text.

`.max()` finds the maximum of each column independently: maximum Close and maximum Volume can come from different rows. It does not retrieve the entire record with the highest Close.

Grouped `.describe()` reports count, mean, sample standard deviation, min, quartiles, and max for each numeric measurement. It produces hierarchical measurement/statistic columns; [[Stacking and Unstacking]] can move the statistic level into rows. `display.precision` changes display formatting, not stored values; the slide sets 2 despite its comment saying 3.

## Grouping by multiple columns

```python
# Repeated observations within one symbol and day:
# daily_groups = prices.groupby(["Symbol", "Date"])
# rows_per_day = daily_groups.size()
# daily_max = daily_groups[["Price", "Volume"]].max()
# for (symbol, date), observations in daily_groups:
#     print(symbol, date, len(observations))
```

Each group is identified by a `(Symbol, Date)` tuple, and aggregated results normally have a [[MultiIndex]]. `.size()` checks how many observations share each identity. Multiple observations per day are valid records, so do not remove them merely because their grouping keys repeat.

A Symbol-only grouping counts rows across all dates; a Symbol/Date grouping counts each day separately. The slide 25 output requires the latter grouping even though its assignment is omitted there.

## Plot a summary

```python
import matplotlib.pyplot as plt

ax = means.plot.bar()
ax.set_ylabel("Mean petal length (cm)")
plt.show()
```

## How it connects

- [[Summary Statistics]] defines the reductions you apply to groups.
- [[Bar Charts]] displays aggregated values.
- [[Pivoting and Reshaping]] combines grouping with a different table layout through `pivot_table()`.
- [[Selecting and Filtering Data]] selects records, while grouping summarizes them.

## Lecture sources

[[Lecture Sources#Week 11 Part 2]] (slides 10–14, 17), [[Lecture Sources#Week 9 Part 1]] (slide 17), [[Lecture Sources#Week 13 Part 1]] (slides 19–27).

Back to [[CS 176 - Start Here]].
