---
tags:
  - cs176/concept
aliases:
  - "Hierarchical indexing"
---

# MultiIndex

A MultiIndex identifies rows or columns using several levels. In state population data, a state name alone is incomplete; the pair `(State, Year)` identifies the observation.

```python
import pandas as pd

pop = pd.DataFrame({"State": ["Texas", "Texas", "Indiana", "Indiana"],
                    "Year": [2000, 2010, 2000, 2010],
                    "Total": [20, 25, 6, 7], "Under18": [5, 6, 1, 2]})
indexed = pop.set_index(["State", "Year"]).sort_index()
```

`State` and `Year` now form the index. They are no longer ordinary data columns. The DataFrame is still two-dimensional. MultiIndex itself does not enforce unique key combinations.

### Flat columns versus hierarchical index

`pop` with `State` and `Year` as ordinary columns:

| State | Year | Total | Under18 |
| --- | --- | --- | --- |
| Texas | 2000 | 20 | 5 |
| Texas | 2010 | 25 | 6 |
| Indiana | 2000 | 6 | 1 |
| Indiana | 2010 | 7 | 2 |

`indexed` after `set_index(['State', 'Year'])`: State and Year become index levels, so only Total and Under18 remain as data columns.

| State | Year | Total | Under18 |
| --- | --- | --- | --- |
| **Indiana** | **2000** | 6 | 1 |
| | **2010** | 7 | 2 |
| **Texas** | **2000** | 20 | 5 |
| | **2010** | 25 | 6 |

### Index as a tree

```mermaid
graph TD
    Root["(State, Year) index"]
    TX["Texas"]
    IN["Indiana"]
    TX2000["2000<br/>Total 20, Under18 5"]
    TX2010["2010<br/>Total 25, Under18 6"]
    IN2000["2000<br/>Total 6, Under18 1"]
    IN2010["2010<br/>Total 7, Under18 2"]
    Root --> TX
    Root --> IN
    TX --> TX2000
    TX --> TX2010
    IN --> IN2000
    IN --> IN2010
```

The outer level (State) branches into the inner level (Year), and each leaf is one observation. Selecting `indexed.loc["Texas"]` returns a whole branch; `indexed.loc[("Texas", 2010), :]` returns a single leaf.

## Selecting rows

```python
indexed.loc["Texas"]                          # all years for Texas
indexed.loc[("Texas", 2010), :]               # one row as a Series
indexed.loc[("Texas", 2010), "Under18"]       # one scalar: 6
indexed.loc[("Texas", [2000, 2010]), :]       # selected years in Texas
indexed.loc[(["Texas", "Indiana"], slice(None)), "Total"]
indexed.loc[(slice(None), 2010), :]           # 2010 for every state
indexed.loc[:, :]                            # the whole table
```

The tuple selects index levels in order. The final selector after the tuple chooses data columns. `slice(None)` means “all labels at this level.” A bare `:` cannot appear as an ordinary tuple element in Python code.

Sort the index before range slicing. A sorted hierarchy supports more predictable access. Performance depends on the selection, sorting, and data size; an inner-level query is not automatically as fast as every other lookup.

## Joining and returning to columns

```python
# If seniors also has the State, Year index:
# joined = pd.merge(indexed, seniors, how="outer",
#                   left_index=True, right_index=True)
flat = indexed.reset_index()
```

An inner merge keeps shared State/Year pairs. An outer merge keeps their union and creates missing measurements where a pair exists on only one side. `reset_index()` brings identifying levels back into columns. `reset_index(drop=True)` would discard those index labels instead.

## MultiIndex columns

```python
wide = pop.pivot(index="Year", columns="State", values=["Total", "Under18"])
wide["Total"]                    # totals for all states
wide[("Total", "Texas")]        # one Series
wide.loc[[2000, 2010], ("Total", ["Indiana", "Texas"])]
```

Column tuples work like row tuples. The outer column level here is the measurement; the inner level is the state.

## How it connects

- [[Indexing and Alignment]] supplies the label-based selection rules.
- [[Grouping and Aggregation]] often creates MultiIndex results with multiple grouping keys.
- [[Merging and Joins]] can align composite identities.
- [[Stacking and Unstacking]] moves index levels between rows and columns.
- [[Pivoting and Reshaping]] can create hierarchical columns from several measurements.

## Lecture sources

[[Lecture Sources#Week 12 Part 2]] (slides 3–13, 16–18), [[Lecture Sources#Week 13 Part 1]] (slides 11–18, 25–27).

Back to [[CS 176 - Start Here]].
