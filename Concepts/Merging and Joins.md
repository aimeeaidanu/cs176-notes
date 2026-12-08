---
tags:
  - cs176/concept
aliases:
  - "pd.merge"
  - "Join types"
  - "Merge cardinality"
---

# Merging and Joins

A merge matches rows using a **key**: one or more identifying columns or index levels. `how` chooses which keys survive.

```python
import pandas as pd

students = pd.DataFrame({"SID": [1, 2], "Name": ["Ana", "Ben"]})
gpa = pd.DataFrame({"SID": [2, 3], "GPA": [3.8, 3.5]})
result = pd.merge(students, gpa, on="SID", how="left")
# SID 1: Ana, missing GPA. SID 2: Ben, GPA 3.8.
```

## Join types

| `how` | Keys retained | For left keys {1, 2} and right keys {2, 3} |
| --- | --- | --- |
| `"inner"` (default) | Present on both sides | 2 |
| `"left"` | All left-side keys | 1, 2 |
| `"right"` | All right-side keys | 2, 3 |
| `"outer"` | All keys from either side | 1, 2, 3 |

Unmatched measurements become missing values. Retaining keys does not guarantee the same number of rows: repeated matches can expand them.

### Which keys survive, visualized

```mermaid
flowchart LR
    L["Left keys<br/>1, 2"]
    R["Right keys<br/>2, 3"]
    INNER["inner -> 2"]
    LEFT["left -> 1, 2"]
    RIGHT["right -> 2, 3"]
    OUTER["outer -> 1, 2, 3"]
    L -->|both sides| INNER
    R -->|both sides| INNER
    L -->|all left| LEFT
    R -->|all right| RIGHT
    L -->|either side| OUTER
    R -->|either side| OUTER
```

Key 2 is the only shared key, so `inner` keeps just 2. `left` keeps every left key (1, 2), `right` keeps every right key (2, 3), and `outer` keeps the union (1, 2, 3).

### Left merge, before and after

The code above merges the students table with the gpa table using `how="left"`. The left keys are SID 1 and 2; the right keys are SID 2 and 3.

**students (left)**

| SID | Name |
| --- | --- |
| 1 | Ana |
| 2 | Ben |

**gpa (right)**

| SID | GPA |
| --- | --- |
| 2 | 3.8 |
| 3 | 3.5 |

**result = `pd.merge(students, gpa, on="SID", how="left")`**

| SID | Name | GPA |
| --- | --- | --- |
| 1 | Ana | NaN |
| 2 | Ben | 3.8 |

SID 1 has no match in gpa, so its GPA is missing. SID 2 matches, so Ben receives GPA 3.8. SID 3 exists only on the right, so a left merge drops it.

## Specifying keys

```python
pd.merge(left, right, on="SID")
pd.merge(left, right, on=["SID", "Name"])
pd.merge(left, right, left_on="Student_ID", right_on="SID")
pd.merge(left, right, left_index=True, right_on="SID")
pd.merge(left, right, left_index=True, right_index=True)
```

These patterns assume the named columns/indexes exist. When `on` is omitted, Pandas uses common column names. That can accidentally include `Score` as a key when you intended it as a measurement.

Use explicit keys and distinguish overlapping measurement columns:

```python
pd.merge(cs101, cs200, on="SID", suffixes=("_101", "_200"))
```

Suffixes distinguish same-named non-key columns. They do not change matching rules.

## Relationships and row counts

| Relationship | Keys on left / right | Effect for a matching key |
| --- | --- | --- |
| One-to-one | Unique / unique | One paired row |
| One-to-many | Unique / repeated | Left information appears for each right match |
| Many-to-one | Repeated / unique | Each left record receives the right information |
| Many-to-many | Repeated / repeated | Every left match pairs with every right match |

If a key appears 2 times on the left and 3 times on the right, the matching part contributes **6 rows**. That is a Cartesian product within that key, not an arbitrary duplication bug.

```mermaid
flowchart LR
    L1["Left row 1"]
    L2["Left row 2"]
    R1["Right row 1"]
    R2["Right row 2"]
    R3["Right row 3"]
    L1 --> R1
    L1 --> R2
    L1 --> R3
    L2 --> R1
    L2 --> R2
    L2 --> R3
```

Each of the 2 left rows pairs with each of the 3 right rows, giving 2 x 3 = 6 output rows for that key.

For a grading table expected to have one row per student, `validate="one_to_one"` can detect unexpected repeated keys. `indicator=True` adds an `_merge` column describing match origin. These are useful checks in addition to the lecture examples.

## Ordering

Inner and left merges generally preserve left-key order, right merges preserve right-key order, and outer joins sort keys lexicographically. `sort` also affects ordering. If display order matters, sort explicitly after merging. Treat key membership and row counts as the main correctness questions.

## How it connects

- [[Concatenation]] aligns existing index labels instead of finding matches in key columns.
- [[Duplicate Data]] helps check whether keys should be unique.
- [[Missing Data]] handles absent matches after a left, right, or outer join.
- [[MultiIndex]] allows matching composite row identities such as State and Year.

## Lecture sources

[[Lecture Sources#Week 10 Part 2]] (slides 3–16), [[Lecture Sources#Week 12 Part 2]] (slides 10–12).

Back to [[CS 176 - Start Here]].
