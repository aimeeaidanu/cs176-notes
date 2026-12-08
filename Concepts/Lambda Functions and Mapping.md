---
tags:
  - cs176/concept
aliases:
  - "Lambda"
  - "Series.map"
---

# Lambda Functions and Mapping

A lambda creates a small unnamed function. `Series.map()` applies a function or lookup to each value of a Series and returns a Series with the same index.

```python
import pandas as pd

scores = pd.Series([72, 85, 91])
raised = scores.map(lambda x: x + 10)        # [82, 95, 101]
decades = scores.map(lambda x: (x // 10) * 10)  # [70, 80, 90]
```

In `lambda x: x + 10`, `x` is the input and `x + 10` is the returned expression. It is equivalent to:

```python
def add_ten(x):
    return x + 10
```

### Before and after on `[72, 85, 91]`

| Original `x` | `map(lambda x: x + 10)` | `map(lambda x: (x // 10) * 10)` |
| --- | --- | --- |
| 72 | 82 | 70 |
| 85 | 95 | 80 |
| 91 | 101 | 90 |

The first lambda adds 10 to each value; the second keeps the tens place and drops the remainder.

Mapping does not overwrite the input. To keep a change, assign it: `df["Grade"] = df["Grade"].map(lambda x: x + 10)`.

For simple arithmetic, direct Series operations are usually clearer: `scores + 10`. The slides use mapping to show how a function transforms each value.

## How it connects

- [[Data Transformation]] uses a mapped function or direct arithmetic for z-scores.
- [[Binning]] handles interval membership more directly than a long chain of conditions.
- [[Indexing and Alignment]] explains the preserved labels on the returned Series.

## Lecture sources

[[Lecture Sources#Week 10 Part 1]] (slides 7–9).

Back to [[CS 176 - Start Here]].
