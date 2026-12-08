---
tags:
  - cs176/concept
---

# Selecting and Filtering Data

**Column selection** chooses variables. **Row filtering** chooses observations. A Boolean mask contains one `True` or `False` decision for each row.

```python
import pandas as pd

df = pd.DataFrame({"Age": [17, 20, 22], "Score": [95, 85, 92],
                   "City": ["Boston", "Chicago", "Boston"]})
mask = (df["Age"] >= 18) & (df["Score"] >= 90)
chosen = df.loc[mask, ["City", "Score"]]  # third row only
```

### Before and after the Boolean mask

| Row | Age | Score | City | `Age >= 18 & Score >= 90` | In `chosen`? |
| --- | --- | --- | --- | --- | --- |
| 0 | 17 | 95 | Boston | False | no |
| 1 | 20 | 85 | Chicago | False | no |
| 2 | 22 | 92 | Boston | True | yes |

Row 0 fails the age test and row 1 fails the score test, so only row 2 passes both conditions. `chosen` keeps that row with just the `City` and `Score` columns.

## Common selectors

| Need                              | Expression                                  |
| --------------------------------- | ------------------------------------------- |
| One column as a Series            | `df["Score"]`                               |
| Several columns as a DataFrame    | `df[["City", "Score"]]`                     |
| Either condition                  | `(df["Age"] < 18) \| (df["Score"] >= 90)`   |
| Invert a mask                     | `~mask`                                     |
| Membership                        | `df["City"].isin(["Boston", "Chicago"])`    |
| Missing or present                | `df["Score"].isna()`, `df["Score"].notna()` |
| Column labels containing a string | `df.filter(like="Score")`                   |
| Random rows                       | `df.sample(n=2, random_state=42)`           |

Use `&`, `|`, and `~` with Series, and parenthesize each comparison. Python's `and` and `or` do not combine whole Series element by element.

## filter is about labels

`df.filter(items=["City", "Score"])` selects columns by label by default. It does **not** inspect cell values. `axis=0` allows filtering row labels instead.

Sampling uses `replace=False` by default. `random_state` makes a sample repeatable for the same data and compatible software environment.

For an independently editable subset, use `chosen = df.loc[mask].copy()`. To deliberately change the original, assign in one step: `df.loc[mask, "Score"] = 100`.

## How it connects

- [[Duplicate Data]] and [[Missing Data]] produce Boolean masks using the same mechanism.
- [[Grouping and Aggregation]] summarizes subsets systematically rather than writing a filter for every category.
- [[Data Wrangling]] includes selection as the subsetting step.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 26–30), [[Lecture Sources#Week 9 Part 2]] (slides 8, 18).

Back to [[CS 176 - Start Here]].
