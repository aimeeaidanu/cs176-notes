---
tags:
  - cs176/concept
---

# Choosing a Plot

Start with the question a reader should answer. Then choose the variables and visual form that make that answer easy to see.

| Reader's question | Useful form | Read next |
| --- | --- | --- |
| Are two numeric variables related? | Scatterplot | [[Scatter and Line Plots]] |
| How does a measurement change over ordered time or x-values? | Line plot | [[Scatter and Line Plots]] |
| What is the distribution of one numeric variable? | Histogram or KDE | [[Histograms and Density Plots]] |
| How do category totals or means compare? | Bar chart | [[Bar Charts]], [[Grouping and Aggregation]] |
| How do several measurements compare within each category? | Grouped bars | [[Bar Charts]] |
| How do additive parts contribute to totals? | Stacked bars | [[Bar Charts]] |
| How do medians, spread, and unusual values compare across groups? | Box plot | [[Box Plots and Outliers]] |
| What shapes do the group distributions have? | Violin plot | [[Box Plots and Outliers]] |

A histogram's x-axis is a numeric interval. A bar chart's x-axis represents categories, even if category names happen to be numbers.

## Decision flow

Route from the reader's question to a plot, then follow the linked note for the API.

```mermaid
flowchart TD
    Q{"What is the reader's question?"}
    C["Compare categories"]
    D["Show the distribution<br/>of one numeric variable"]
    R["Relationship between<br/>two numeric variables"]
    T["Trend over ordered time<br/>or x-values"]
    BAR["Bar chart<br/>[[Bar Charts]]"]
    HIST["Histogram or KDE<br/>[[Histograms and Density Plots]]"]
    BOX["Box or violin plot<br/>[[Box Plots and Outliers]]"]
    SCAT["Scatterplot<br/>[[Scatter and Line Plots]]"]
    LINE["Line plot<br/>[[Scatter and Line Plots]]"]
    Q --> C --> BAR
    Q --> D
    D -->|full shape| HIST
    D -->|compare groups| BOX
    Q --> R --> SCAT
    Q --> T --> LINE
```

The wikilinks render as plain text inside the diagram; open the matching section below or the note itself to continue: [[Bar Charts]], [[Histograms and Density Plots]], [[Scatter and Line Plots]], [[Box Plots and Outliers]].

## Other forms illustrated or named

The decks show these as context or possibilities rather than developing their Python APIs:

| Form | What it emphasizes |
| --- | --- |
| Dot chart | Values through point positions on a common scale |
| Lollipop chart | A dot at each value with a stem to its baseline |
| Slopegraph | Change between two ordered endpoints, with a line for each entity |
| Area or stacked-area chart | Magnitudes over an ordered variable, and possibly their composition |
| Map | Geographic location and spatial patterns |
| Pie chart | Parts of a whole through angles and areas |
| Contour plot | Equal-value curves for a quantity over two coordinates |
| Spectrogram | Frequency content as it changes over time |

The Playfair examples illustrate early line, area, and bar graphics. The linked Rosling video illustrates how position, marker size, color, and time can communicate several variables together. These examples reinforce choosing visual encodings for the question rather than memorizing one chart command.

## Plan the data first

For “mean petal length by species,” use [[Grouping and Aggregation]] before drawing bars. For “distribution of petal length by species,” keep the measurements in each group and use box plots. A mean alone cannot describe the within-group spread.

[[Summary Statistics#Why plots still matter|Anscombe's quartet]] demonstrates why checking a visual pattern matters even when summaries match.

## How it connects

- [[Matplotlib Figures and Axes]] implements the chosen graphic.
- [[Visualization Design]] improves labels, comparisons, and scales.
- [[Pivoting and Reshaping]] arranges data for the comparison you need.

## Lecture sources

[[Lecture Sources#Week 10 Part 2]] (slides 17–21), [[Lecture Sources#Week 11 Part 1]] (slides 3–4, 15), [[Lecture Sources#Week 12 Part 1]] (slides 13–21).

Back to [[CS 176 - Start Here]].
