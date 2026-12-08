---
tags:
  - cs176/home
---

# CS 176 - Start Here

These notes connect the Week 9–13 lectures into one data-analysis workflow. Start with the plain-language concept pages. The lecture guides connect those concepts back to the order taught in class.

**The central question:** How do we turn several messy tables into a trustworthy answer and a useful plot?

Open [[CS 176 - Workflow.canvas|the visual workflow]] for a navigable overview. Every box opens a note. Obsidian's local graph and Backlinks pane show the other connections around your current topic.

## Learn in this order

| Step                       | Main idea                                                           | Start with                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1. Understand the table    | Rows are observations, columns are variables, indexes identify rows | [[Pandas Data Structures]], [[Indexing and Alignment]]                                                                        |
| 2. Keep relevant data      | Select observations and variables, then order them usefully         | [[Selecting and Filtering Data]], [[Sorting and Renaming]]                                                                    |
| 3. Clean it                | Investigate repeated records, missing values, and special codes     | [[Duplicate Data]], [[Missing Data]], [[Filling and Interpolation]]                                                           |
| 4. Transform it            | Put values on useful scales and create categories                   | [[Data Transformation]], [[Lambda Functions and Mapping]], [[Binning]]                                                        |
| 5. Combine it              | Add records or match information about the same entities            | [[Augmenting Data]], [[Concatenation]], [[Merging and Joins]]                                                                 |
| 6. Summarize or reshape it | Compute summaries or arrange measurements for comparison            | [[Summary Statistics]], [[Grouping and Aggregation]], [[MultiIndex]], [[Pivoting and Reshaping]], [[Stacking and Unstacking]] |
| 7. Show the answer         | Choose a graphic and make the comparison readable                   | [[Choosing a Plot]], [[Matplotlib Figures and Axes]], [[Visualization Design]]                                                |

[[Data Wrangling]] is the umbrella for preparation. [[Worked Example - Student Scores]] follows the whole process with runnable Python. [[CS 176 - Practice Questions]] checks understanding with answers you can reveal.

## Find a lecture

| Lecture | Lecture guide | Main concepts |
| --- | --- | --- |
| Week 7 Part 2 foundation | [[W7P2 - Intro to Pandas]] | DataFrames, inspection, selection, summaries |
| Week 9 Part 1 | [[W9P1 - Data Wrangling]] | Indexing, sorting, augmentation, filtering |
| Week 9 Part 2 | [[W9P2 - Data Cleaning]] | Duplicates, replacement, missing data, interpolation |
| Week 10 Part 1 | [[W10P1 Data Transformation]] | Scaling, lambdas, binning, concatenation |
| Week 10 Part 2 | [[W10P2 - Merging]] | Keys, join types, relationships, introduction to visualization |
| Week 11 Parts 1 and 2 | [[W11P1&2 - Visualization]] | Scatter/line plots, histograms, KDE, groupby, bars, box plots |
| Week 12 Part 1 | [[W12P1 - Box Plots]] | Quartiles, outliers, chart selection, perception, baselines |
| Week 12 Part 2 | [[W12P2 - MultiIndex and Pivoting]] | Hierarchical indexes, index joins, pivot, pivot_table |
| Week 13 Part 1 | [[W13P1 - Stacking and Grouping]] | Pivot-table review, stack/unstack, split/apply/combine, multi-key groupby |

## Choose by the question you have

- “Why did my rows match the wrong people?” Read [[Indexing and Alignment]], then [[Concatenation]].
- “Why did my merged table gain rows?” Read [[Merging and Joins#Relationships and row counts]].
- “Why is my average wrong?” Check [[Missing Data]], [[Data Transformation]], and [[Summary Statistics#What axis means in a reduction]].
- “What is the difference between groupby and pivot?” Read [[Grouping and Aggregation]] and [[Pivoting and Reshaping]].
- “How do I move an index level between rows and columns?” Read [[Stacking and Unstacking]].
- “Which plot do I use?” Read [[Choosing a Plot]], then [[Scatter and Line Plots]], [[Histograms and Density Plots]], [[Bar Charts]], or [[Box Plots and Outliers]].
- “Why don't my hand quartiles match Python?” Read [[Box Plots and Outliers#Worked lecture example]].

## How to use the links

Follow the “How it connects” sections to understand why topics belong together. Each concept points back to specific slide ranges in [[Lecture Sources]]. Follow a lecture link there to open the original deck.

Examples using small invented datasets are teaching examples. They do not reproduce the unavailable lecture CSV files. Additional practical methods are labeled where they extend the slides. The Week 7 slide deck was not supplied; its foundation page comes from your existing Week 7 note.

Your seven original note filenames now serve as concise lecture guides. Detailed explanations live in the concept notes so you have one place to study each topic. The original text is saved in [[Sources/Original Notes before linking.zip|the original-notes backup]].
