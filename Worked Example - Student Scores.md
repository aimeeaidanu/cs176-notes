---
tags:
  - cs176/example
---

# Worked Example - Student Scores

This small invented dataset connects [[Data Wrangling]] to the plotting lectures. Each block continues from the previous one. Run them in order in a Python environment with Pandas, NumPy, and Matplotlib. No external CSV files are needed.

**Question:** What is the average percentage score in each section, and what does each section's score distribution look like?

## 1. Inspect the raw records

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

raw = pd.DataFrame({
    "SID": [1, 2, 2, 3, 4],
    "Test1": [40, 45, 45, -999, 35],  # out of 50; -999 is a missing code
    "Test2": [90, 80, 80, 70, 85],    # percentage points
})
roster = pd.DataFrame({"SID": [1, 2, 3, 4], "Section": ["A", "A", "B", "B"]})
print(raw.shape)  # (5, 3)
print(raw.dtypes)
```

[[Pandas Data Structures]] helps you inspect the table. Here a valid record should represent one student's scores, and `SID` identifies the student.

## 2. Clean known problems

```python
scores = raw.drop_duplicates().copy()
scores["Test1"] = scores["Test1"].replace(-999, np.nan)
print(scores.isna().sum())
# Only Test1 has a missing value, in SID 3's row.
```

The repeated SID 2 row is an exact duplicate. See [[Duplicate Data]]. The `-999` sentinel is unavailable data, not a terrible real exam score. See [[Missing Data]].

For this example, assume we recovered SID 3's true score from the grader as **30 out of 50**. This is an explicit fictional assumption, not an estimate inferred from the other students.

```python
scores.loc[scores["SID"] == 3, "Test1"] = 30
```

In a real dataset, use the appropriate missing-data policy rather than inventing a score. [[Filling and Interpolation]] explains alternatives when a value cannot be recovered.

## 3. Put the tests on the same scale

```python
scores["Test1Percent"] = scores["Test1"] / 50 * 100
scores["Grade"] = scores[["Test1Percent", "Test2"]].mean(axis=1)
print(scores[["SID", "Grade"]].to_string(index=False))
# SID 1: 85.0; SID 2: 85.0; SID 3: 65.0; SID 4: 77.5
```

[[Data Transformation]] makes the tests comparable. `axis=1` averages across the two measurements within each row. This example weights both tests equally after conversion.

## 4. Match scores to the roster

```python
combined = pd.merge(roster, scores, on="SID", how="left", validate="one_to_one")
assert len(combined) == 4
```

[[Merging and Joins]] matches students by ID and keeps every roster entry. Concatenating these tables side by side would require their row indexes to already identify the same students. See [[Concatenation]].

## 5. Turn scores into categories

```python
combined["Category"] = pd.cut(
    combined["Grade"], bins=[-1, 59, 69, 89, 110],
    labels=["Fail", "Pass", "Good", "Excellent"])
print(combined["Category"].value_counts(sort=False))
# Fail 0, Pass 1, Good 3, Excellent 0
```

[[Binning]] uses the lecture's interval boundaries. The category describes each student; it does not summarize the whole section yet.

## 6. Summarize and reshape

```python
section_means = combined.groupby("Section")["Grade"].mean()
print(section_means)
# A: 85.00; B: 71.25

wide = combined.pivot(index="SID", columns="Section", values="Grade")
pivot_means = combined.pivot_table(index="Section", values="Grade", aggfunc="mean")
assert np.allclose(section_means.to_numpy(), pivot_means["Grade"].to_numpy())
```

[[Grouping and Aggregation]] produces one mean per section. `pivot()` rearranges individual grades into a wider layout, with missing cells for sections a student does not belong to. `pivot_table()` computes section averages. See [[Pivoting and Reshaping]].

We can also identify each record by section and student:

```python
indexed = combined.set_index(["Section", "SID"]).sort_index()
print(indexed.loc[("B", 3), "Grade"])  # 65.0
```

That is a [[MultiIndex]] lookup, using the tuple as the row identity.

## 7. Show both the means and the distributions

```python
fig, axes = plt.subplots(1, 2, figsize=(9, 4))
section_means.plot.bar(ax=axes[0], rot=0)
axes[0].set_title("Mean grade by section")
axes[0].set_ylabel("Grade (%)")
axes[0].set_ylim(0, 100)

labels, groups = [], []
for section, rows in combined.groupby("Section"):
    labels.append(section)
    groups.append(rows["Grade"].to_numpy())
axes[1].boxplot(groups)
axes[1].set_xticks(range(1, len(labels) + 1))
axes[1].set_xticklabels(labels)
axes[1].set_title("Grade distribution by section")
axes[1].set_xlabel("Section")
axes[1].set_ylabel("Grade (%)")
axes[1].set_ylim(0, 100)
fig.tight_layout()
plt.show()
```

The [[Bar Charts|bar chart]] compares averages. The [[Box Plots and Outliers|box plot]] uses the underlying grades to show spread. With only two students per section, these summaries provide little evidence about a larger population. This is a mechanics example.

[[Matplotlib Figures and Axes]] explains the two-panel layout. [[Visualization Design]] explains the zero baseline and consistent grade scale.

Back to [[CS 176 - Start Here]]. Concepts and lecture references: [[Lecture Sources]].
