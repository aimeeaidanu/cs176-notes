---
tags:
  - cs176/concept
aliases:
  - "pivot"
  - "pivot_table"
  - "Long and wide data"
---

# Pivoting and Reshaping

Reshaping changes how existing observations occupy rows and columns. It does not necessarily change the measured values.

- **Long format:** a row for each entity/time combination, with measurements in a few columns.
- **Wide format:** entities or times spread into separate columns, making comparisons across a row easier.

## pivot reshapes unique pairs

```python
import pandas as pd

stocks = pd.DataFrame({"Symbol": ["AAA", "AAA", "BBB", "BBB"],
                       "Date": ["Mon", "Tue", "Mon", "Tue"],
                       "Close": [10, 12, 20, 24]})
wide = stocks.pivot(index="Symbol", columns="Date", values="Close")
```

The long input has one row per Symbol/Date pair:

| Symbol | Date | Close |
| --- | --- | --- |
| AAA | Mon | 10 |
| AAA | Tue | 12 |
| BBB | Mon | 20 |
| BBB | Tue | 24 |

`pivot()` moves the Date values into column labels, giving the wide result:

| Symbol | Mon | Tue |
| --- | --- | --- |
| AAA | 10 | 12 |
| BBB | 20 | 24 |

Each Close value keeps the same number; only its position changes. The long-to-wide move is shown below.

```mermaid
flowchart LR
    L["long<br/>Symbol / Date / Close<br/>one row per pair"]
    Wi["wide<br/>Symbol rows<br/>Mon / Tue columns"]
    L -->|"pivot(): Date values become columns"| Wi
```

`index` chooses row identities, `columns` chooses the values that become column labels, and `values` chooses the measurement placed in each cell.

If a Symbol/Date pair is absent, that cell is missing. If a pair occurs more than once, `pivot()` raises an error because it cannot choose which measurement belongs in the cell.

## pivot_table also aggregates

```python
averages = stocks.pivot_table(index="Symbol", values="Close", aggfunc="mean")
# AAA: 11.0, BBB: 22.0
```

`pivot_table()` defaults to `aggfunc="mean"`. It can summarize multiple observations per output cell. Use an aggregation that fits the question, such as `"sum"` for a total or `"count"` for non-missing measurements.

| Need | Method |
| --- | --- |
| Reposition existing unique measurements | `pivot()` |
| Summarize records into cells | `pivot_table()` |
| Compute one summary per group without widening | `groupby(...).mean()` or another reduction |

```mermaid
flowchart TD
    Q{"Do Symbol/Date pairs repeat?"}
    W{"Do you want a wider table?"}
    P["pivot()<br/>reposition unique pairs<br/>no aggregation"]
    PT["pivot_table()<br/>aggregate duplicates<br/>into each cell"]
    G["groupby(...).mean()<br/>summarize per group<br/>without widening"]
    Q -->|no, each pair unique| P
    Q -->|yes, duplicates exist| W
    W -->|yes| PT
    W -->|no| G
```

`pivot()` only repositions values when each identity is unique. `pivot_table()` adds an aggregation step so repeated identities collapse into one cell. `groupby(...).mean()` summarizes per group but keeps the result long.

`fill_value` replaces missing values in the resulting pivot table. It does not prove that the true measurement was zero. `margins=True` adds overall summaries. These are additional options shown in the Week 13 API signature, beyond its worked mean example.

## Multiple measurements

```python
# With suitable columns in pop:
# pop.pivot(index="Year", columns="State", values="Total")
# pop.pivot(index="Year", columns="State", values=["Total", "Under18"])
```

One value column produces ordinary state columns. A list of measurements produces [[MultiIndex]] columns such as `("Total", "Texas")`. Omitting `values` uses the remaining measurement columns.

If your identifiers are currently in the index, call `reset_index()` before the lecture's column-based pivot examples.

## Returning to long format

[[Stacking and Unstacking]] moves existing index levels between columns and rows, as taught in Week 13.

As a practical extension, `melt()` reverses this kind of single-measurement widening:

```python
long_again = wide.reset_index().melt(
    id_vars="Symbol", var_name="Date", value_name="Close")
```

## How it connects

[[Grouping and Aggregation]] explains the summary step in a pivot table. [[Duplicate Data]] helps diagnose repeated cell identities. [[Missing Data]] explains empty output cells. [[Choosing a Plot]] helps decide which layout makes plotting easier.

## Lecture sources

[[Lecture Sources#Week 12 Part 2]] (slides 14–22), [[Lecture Sources#Week 13 Part 1]] (slides 4–7). `melt()` is an added explanation for returning to long format, rather than a method taught in these slides.

Back to [[CS 176 - Start Here]].
