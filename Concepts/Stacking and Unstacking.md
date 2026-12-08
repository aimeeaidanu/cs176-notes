---
tags:
  - cs176/concept
aliases:
  - "stack"
  - "unstack"
---

# Stacking and Unstacking

`stack()` moves a column index level into the innermost row index. `unstack()` moves a row index level into the innermost column index. Both rearrange measurements without calculating group summaries.

| Operation | Default level | Typical result |
| --- | --- | --- |
| `df.stack()` | Last column level (`-1`) | Taller DataFrame, or Series when no column levels remain |
| `obj.unstack()` | Last row-index level (`-1`) | Wider DataFrame when the row index is a MultiIndex |

## Weather example

This small teaching dataset follows the lecture's City/Date/high/low structure; it is not the full lecture CSV.

```python
import pandas as pd

weather = pd.DataFrame({
    "City": ["Chicago", "Chicago", "Miami", "Miami"],
    "Date": ["1/1/20", "1/2/20", "1/1/20", "1/2/20"],
    "High Temperature": [41, 48, 78, 78],
    "Low Temperature": [23, 37, 62, 69],
})
wide = weather.pivot(index="City", columns="Date")
tall = wide.stack(level="Date")
```

`wide` has City rows and two column levels: measurement, then Date. `tall` has `(City, Date)` rows and ordinary High Temperature and Low Temperature columns. For example, Chicago on 1/1/20 still has high 41 and low 23.

### Before and after

`wide`: City rows, with measurement as the outer column level and Date as the inner column level.

| City | High 1/1/20 | High 1/2/20 | Low 1/1/20 | Low 1/2/20 |
| --- | --- | --- | --- | --- |
| Chicago | 41 | 48 | 23 | 37 |
| Miami | 78 | 78 | 62 | 69 |

`tall` after `stack(level="Date")`: the Date column level drops down into the rows, leaving High and Low as plain columns.

| City | Date | High Temperature | Low Temperature |
| --- | --- | --- | --- |
| Chicago | 1/1/20 | 41 | 23 |
| Chicago | 1/2/20 | 48 | 37 |
| Miami | 1/1/20 | 78 | 62 |
| Miami | 1/2/20 | 78 | 69 |

### Direction of stack and unstack

```mermaid
flowchart LR
    W["wide<br/>City rows<br/>measurement / Date columns"]
    T["tall<br/>(City, Date) rows<br/>High / Low columns"]
    W -->|"stack(): last column level (-1) down into rows"| T
    T -->|"unstack(): last row level (-1) up into columns"| W
```

`stack()` takes the innermost column level and pushes it down into the row index. `unstack()` takes the innermost row level and lifts it up into the columns. The default level is the last one (`-1`) in both directions.

You can also establish the City/Date row index directly with `weather.set_index(["City", "Date"])`. Pivoting first is useful for demonstrating how column levels move.

## Choosing a level

```python
by_measurement = wide.stack(level=0)
# Row levels: City, measurement. Columns: Date.

by_date = wide.stack(level=-1)  # same as level="Date"
stacked = by_date.stack()
# Series indexed by City, Date, and measurement.
```

Levels can be selected by integer position, name, or a list. `0` is the outermost level; `-1` is the innermost. The original measurement level is unnamed here, so use `0` to select it on `wide`.

Once all column levels have moved into the index, the result is a Series. A Series has no `.stack()` method, so stacking cannot continue indefinitely.

## Unstacking and missing combinations

```python
measurements = stacked.unstack()      # High/Low become columns
wide_again = measurements.unstack("Date")
# Same City rows and measurement/Date columns as wide.
```

Specify `level` to choose which row level becomes columns. Missing row/column combinations can produce missing cells. `unstack(fill_value=0)` fills cells introduced by reshaping, but use zero only if it represents a meaningful value. Duplicate identities for the intended output cell prevent unstacking until you resolve or aggregate them.

Unstacking a Series with a MultiIndex produces a DataFrame. A DataFrame with a single-level row index can unstack into a Series; subsequent behavior depends on the object's type and remaining levels. Check the index names and result type rather than assuming repeated calls always reverse in the same order.

The slides show the older `stack(level=-1, dropna=True)` API. Missing-value handling differs across Pandas stack implementations: older versions allow `dropna=False` to preserve missing entries; versions using the new implementation can reject an explicit `dropna` argument. These examples omit it and use complete data.

## How it connects

- [[MultiIndex]] explains the levels that move between axes.
- [[Pivoting and Reshaping]] creates hierarchical columns and distinguishes reshaping from aggregation.
- [[Grouping and Aggregation]] can produce hierarchical summaries that are easier to read after stacking.
- [[Missing Data]] explains why a missing combination is not automatically zero.

## Lecture sources

[[Lecture Sources#Week 13 Part 1]] (slides 8–18, 24).

Back to [[CS 176 - Start Here]].
