---
tags:
  - cs176/concept
---

# Sorting and Renaming

Renaming makes labels usable. Sorting makes row or column order useful. Neither operation automatically gives rows new labels.

```python
# Assume df has Beds, Year, and Price columns.
df = df.rename(columns={"Price": "List Price"})
df = df.rename(index={0: "first_house"})
ordered = df.sort_values(["Beds", "Year"], ascending=[True, False])
```

Here Pandas sorts by `Beds` ascending, then breaks ties by `Year` descending.

### Before and after `sort_values(["Beds", "Year"], ascending=[True, False])`

| Before (Beds, Year) | After (Beds, Year) |
| --- | --- |
| (3, 2001) | (2, 2010) |
| (2, 2010) | (3, 2005) |
| (3, 2005) | (3, 2001) |

Beds rises from 2 to 3 first. Within the two rows that share 3 beds, Year falls from 2005 to 2001 because that key sorts descending.

## Values versus labels

| Operation | Meaning |
| --- | --- |
| `df.sort_values("Year")` | Order rows using values in the Year column |
| `df.sort_index()` | Order rows using row labels |
| `df.sort_index(axis=1)` | Order columns using column labels |
| `df.sort_values("Year", ignore_index=True)` | Sort rows, then replace row labels with `0, 1, ...` |
| `df.columns = ["A", "B", "C"]` | Replace every column label; list length must match |

`ascending=True` and `na_position="last"` are the usual `sort_values` defaults. Most examples return a result that you must assign to keep. Supported methods with `inplace=True` modify the object and return `None`.

Do not write `df = df.sort_values("Year", inplace=True)`: that sets `df` to `None`.

## How it connects

- [[Indexing and Alignment]] explains why sorting changes positions without changing identity.
- [[Scatter and Line Plots]] needs a meaningful row order before drawing a connecting line.
- [[MultiIndex]] uses `sort_index()` before predictable hierarchy slicing.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 6–12).

Back to [[CS 176 - Start Here]].
