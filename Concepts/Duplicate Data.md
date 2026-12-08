---
tags:
  - cs176/concept
aliases:
  - "duplicated"
  - "drop_duplicates"
---

# Duplicate Data

A duplicate depends on the columns you compare. Two employees sharing a team are not necessarily duplicate employees.

```python
import pandas as pd

df = pd.DataFrame({"ID": [1, 2, 1], "Team": ["A", "A", "A"]})
df.duplicated().tolist()                  # [False, False, True]
df.duplicated(subset=["Team"]).tolist()    # [False, True, True]
```

## keep controls which occurrences get flagged

For values `["A", "B", "A"]`:

| `keep` | Duplicate mask | Interpretation |
| --- | --- | --- |
| `"first"` | `[False, False, True]` | Flag later occurrences |
| `"last"` | `[True, False, False]` | Flag earlier occurrences |
| `False` | `[True, False, True]` | Flag every member of a repeated group |

`False` is the Boolean value, not the string `"False"`.

### Before and after on `ID = [1, 2, 1]`

| Row | ID | Team | `duplicated()` | After `drop_duplicates(subset=["ID"])` |
| --- | --- | --- | --- | --- |
| 0 | 1 | A | False | kept |
| 1 | 2 | A | False | kept |
| 2 | 1 | A | True | removed |

Comparing whole rows, row 2 repeats row 0, so `duplicated()` flags it and `drop_duplicates` keeps only the first occurrence of ID 1.

```python
repeated = df.loc[df.duplicated(subset=["ID"], keep=False)]
clean = df.drop_duplicates(subset=["ID"], keep="first")
# Equivalent first-occurrence selection:
clean = df.loc[~df.duplicated(subset=["ID"])]
```

`drop_duplicates(keep=False)` removes **all** rows in repeated groups. That differs from keeping one representative.

## Duplicate column labels

After [[Concatenation]], you may have two columns with the same name:

```python
clean_columns = df.loc[:, ~df.columns.duplicated()]
```

This keeps the first column with each name. It does not compare their contents. Check that the repeated columns actually represent the same information before discarding one.

## How it connects

- [[Selecting and Filtering Data]] uses duplicate masks as selectors.
- [[Merging and Joins]] explains how repeated keys can legitimately produce multiple result rows.
- [[Pivoting and Reshaping]] requires a unique row/column pair for `pivot()`.

## Lecture sources

[[Lecture Sources#Week 9 Part 2]] (slides 5–9), [[Lecture Sources#Week 10 Part 1]] (slide 21).

Back to [[CS 176 - Start Here]].
