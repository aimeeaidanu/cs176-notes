---
tags:
  - cs176/concept
aliases:
  - "pd.concat"
---

# Concatenation

`pd.concat()` combines objects along one axis and aligns labels on the other axis.

## Adding observations

```python
import pandas as pd

a = pd.DataFrame({"Name": ["Ana", "Ben"], "Score": [80, 90]})
b = pd.DataFrame({"Name": ["Cam"], "Score": [85]})
all_students = pd.concat([a, b], axis=0, ignore_index=True)
```

`axis=0` stacks rows and matches columns by their names. Without `ignore_index=True`, the result retains original row labels, which may repeat. Resetting labels does not remove duplicate observations.

To preserve provenance, add a source column before stacking:

```python
a["Group"] = "A"
b["Group"] = "B"
all_students = pd.concat([a, b], ignore_index=True)
```

`keys=["A", "B"]` is another option that creates a hierarchical index, connecting to [[MultiIndex]].

## Adding variables

```python
names = pd.DataFrame({"Name": ["Ana", "Ben"]}, index=[10, 20])
exams = pd.DataFrame({"Exam": [95, 75]}, index=[20, 10])
combined = pd.concat([names, exams], axis=1)
# Ana (label 10) gets 75. Ben (label 20) gets 95.
```

`axis=1` places columns side by side and matches **row index labels**. It does not search the `Name` column for matching people. Two independently numbered tables can silently attach data to the wrong person if their index labels mean different things.

### axis=0 vs axis=1

```mermaid
flowchart TD
    subgraph A0["axis=0: stack rows"]
        direction TB
        TOP["Table a rows"]
        BOT["Table b rows"]
        TOP --- BOT
        NOTE0["match on column names"]
    end
    subgraph A1["axis=1: columns side by side"]
        direction LR
        LEFTC["Table a columns"]
        RIGHTC["Table b columns"]
        LEFTC --- RIGHTC
        NOTE1["match on row index labels"]
    end
```

`axis=0` grows the table downward and lines up columns that share a name. `axis=1` grows the table rightward and lines up rows that share an index label.

### The axis=1 alignment gotcha

The `names` and `exams` tables are numbered independently, so concat pairs them by index label, not by the order you wrote them.

**names**

| index | Name |
| --- | --- |
| 10 | Ana |
| 20 | Ben |

**exams** (note the index order)

| index | Exam |
| --- | --- |
| 20 | 95 |
| 10 | 75 |

**combined = `pd.concat([names, exams], axis=1)`**

| index | Name | Exam |
| ----- | ---- | ---- |
| 10    | Ana  | 75   |
| 20    | Ben  | 95   |

Ana sits at label 10, which matches the exam row labeled 10, so Ana gets 75. Ben sits at label 20, which matches the exam row labeled 20, so Ben gets 95. The alignment follows the labels even though exams was written in the reverse order.

## Parameters to remember

| Parameter | Effect |
| --- | --- |
| `axis=0` / `axis=1` | Stack rows / add columns |
| `join="outer"` | Keep the union of labels on the other axis; absent values become missing |
| `join="inner"` | Keep only shared labels on the other axis |
| `ignore_index=True` | Replace labels on the concatenation axis with consecutive integers |

For `axis=1`, `ignore_index=True` resets **column** labels; row alignment still uses row labels.

## How it connects

- [[Indexing and Alignment]] is the central rule behind concat.
- [[Merging and Joins]] is the right tool when you need to match an ID column.
- [[Duplicate Data]] handles repeated column labels, after checking their meaning.
- [[Augmenting Data]] introduces small-scale additions of rows and columns.

## Lecture sources

[[Lecture Sources#Week 10 Part 1]] (slides 13–21).

Back to [[CS 176 - Start Here]].
