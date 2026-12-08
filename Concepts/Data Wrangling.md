---
tags:
  - cs176/concept
---

# Data Wrangling

Data wrangling means preparing data for the analysis you actually want to perform. Data can be accurate and still have the wrong units, shape, level of detail, or set of variables.

| Task | Question it answers | Related note |
| --- | --- | --- |
| Augmentation | What information should I add? | [[Augmenting Data]], [[Merging and Joins]] |
| Subsetting | Which observations and variables matter? | [[Selecting and Filtering Data]] |
| Cleaning | Which values are missing, wrong, or duplicated? | [[Missing Data]], [[Duplicate Data]] |
| Transformation | How should values be represented? | [[Data Transformation]], [[Binning]] |
| Aggregation | What summary do I need for each group? | [[Grouping and Aggregation]] |
| Reshaping | How should rows and columns be arranged? | [[Pivoting and Reshaping]] |

## A practical order

1. Inspect columns, types, row counts, and example records using [[Pandas Data Structures]].
2. Identify what a row represents and what uniquely identifies it.
3. Select needed data, then investigate missing values and duplicates.
4. Put measurements on comparable scales and combine relevant tables.
5. Group or reshape for the question, then choose a visualization.

These steps can repeat. A join can reveal missing values. A plot can reveal a typo or an unusual observation. Return to cleaning when the evidence calls for it.

## The pipeline, visualized

```mermaid
flowchart LR
    A["Inspect<br/>columns, types, rows"]
    B["Identify row identity<br/>what a row represents"]
    C["Select &amp; clean<br/>subset, missing, duplicates"]
    D["Rescale &amp; combine<br/>comparable scales, joins"]
    E["Group / reshape<br/>for the question"]
    F["Visualize"]
    A --> B --> C --> D --> E --> F
    D -->|join reveals gaps| C
    F -->|plot reveals a typo| C
```

The main path runs left to right. The feedback arrows show that a join or a plot can send you back to cleaning when the evidence calls for it.

## How it connects

[[Worked Example - Student Scores]] follows this process with one small dataset. [[Choosing a Plot]] picks up once you know what you want to show.

## Lecture sources

[[Lecture Sources#Week 9 Part 1]] (slides 15–19). Reshaping develops later in [[Lecture Sources#Week 12 Part 2]] (slides 14–22).

Back to [[CS 176 - Start Here]].
