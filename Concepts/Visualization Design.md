---
tags:
  - cs176/concept
---

# Visualization Design

A good visualization communicates reliable information and makes the relevant pattern easy to see. Decide what comparison the reader should make before selecting a chart or adjusting its appearance.

## Match the form to the task

The Week 12 income/expense example can show either two series or their difference. Two lines support “How do income and expenses each change?” A line of net income supports “When is the surplus or deficit largest?” Both can be useful, but they emphasize different questions.

The stacked-area examples show why an upper segment is hard to compare when its baseline keeps moving. A separate line or shared baseline can make its changes easier to judge.

## Perceptual tasks

People generally compare positions on a common scale more accurately than angles, areas, volumes, or subtle color differences. Favor aligned positions and lengths when precise comparison matters. Use color to distinguish groups or highlight patterns rather than asking it to carry every exact value.

The lecture's chart-selection diagram organizes graphics by the task: comparison, distribution, composition, or relationship. [[Choosing a Plot]] translates those tasks into the plot types taught here.

## Baselines and scales

- Bars encode values through length, so normally start their measurement axis at 0. A bar from 40 to 50 can make a value look much more different from 43 than its full length would suggest.
- Scatterplots and line plots encode position. A focused nonzero range can reveal variation, provided the labels and limits make the scale clear.
- Use the same scale for panels intended for direct comparison, or explain a deliberate difference.
- Keep baselines meaningful for the question. An index relative to a starting date should state that reference clearly.

## Labels and coordinated views

Give axes variable names and units, make legends match plotted groups, and keep category order consistent. Avoid a title that says “Sepal Length” when the code actually plots sepal width.

A scatterplot with marginal histograms shows a relationship and the individual distributions together. Shared axes let the reader connect those views. [[Matplotlib Figures and Axes#Coordinated views with GridSpec]] shows how the lecture constructs this layout.

Use `fig.tight_layout()` or an appropriate layout system to manage spacing. `plt.style.use("ggplot")` and other styles change presentation, while the question, scales, and data remain your responsibility.

## Design principles checklist

> [!tip] Before you publish a chart, check each principle
> - [ ] Bars start their measurement axis at a zero baseline, so length encodes the value honestly.
> - [ ] Precise comparisons rely on position or length on a common scale, not angle, area, or color.
> - [ ] Panels meant for direct comparison use the same scale, or a deliberate difference is explained.
> - [ ] Axes carry variable names and units, legends match the plotted groups, and category order stays consistent.
> - [ ] Any nonzero or indexed baseline states its reference clearly.

## A useful review sequence

1. State the question in a sentence and check that the data answers it.
2. Try a suitable graphic from [[Choosing a Plot]].
3. Remove clutter, correct labels and units, and check baselines.
4. Ask whether a reader can make the intended comparison without guessing.

## How it connects

[[Bar Charts]] illustrates common-baseline and stacking issues. [[Scatter and Line Plots]] shows why order and scale matter. [[Summary Statistics]] and the Anscombe example explain why a convincing-looking summary needs a visual check.

## Lecture sources

[[Lecture Sources#Week 10 Part 2]] (slides 17–21), [[Lecture Sources#Week 12 Part 1]] (slides 10–21, including image-based examples on slides 13–20).

Back to [[CS 176 - Start Here]].
