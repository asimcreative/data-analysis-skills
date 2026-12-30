---
name: honest-chart-design
description: "Picks the chart type that fits the comparison (line, bar, histogram, scatter, slope chart, small multiples) and builds it so it cannot mislead: bars from zero, no dual axes, honest time windows, visible uncertainty and sample sizes, direct labels, colour-blind safe colour and a title that states the finding. Use when someone asks \"which chart should I use\", how to visualize data or results, builds a dashboard or presentation chart, or asks whether a graph is misleading."
license: MIT
---

# Choose the Right Chart and Avoid Misleading Graphs

A chart is an argument made with shapes. Readers trust it faster than a table and check it less. That is why a truncated axis, a cherry-picked date range or a 3D pie can mislead without a single wrong number. This skill picks the chart from the comparison the reader needs, then removes the ways it could deceive.

## Start from the comparison

Write in one sentence what the reader should compare. The chart follows from that.

| The reader needs to see | Use | Avoid |
|---|---|---|
| Change over time | Line chart | Bars for long daily series |
| Values across categories | Bar chart sorted by value | Unsorted bars, pie with many slices |
| Parts of a whole, few parts | Stacked bar or a single 100% bar | 3D pie, donut with 8 or more slices |
| Parts of a whole changing over time | Stacked area or small multiples | Many pies side by side |
| A distribution | Histogram, box plot, dot plot | Only a mean bar |
| Two numeric variables | Scatter plot | Two lines on two axes |
| Before and after per item | Slope chart or dot plot | Clustered bars with many groups |
| Many groups over time | Small multiples on shared axes | One chart with 12 coloured lines |

## Axes

- **Bars start at zero.** Bar length encodes value, so a cut axis exaggerates differences.
- **Lines may start above zero** when the change is the point, but the axis must be clearly labelled, and the range should not make noise look like a crash.
- **Avoid two vertical axes.** The visual crossing point depends on arbitrary scaling. Use two charts, or index both series to 100 at a start date.
- **Log scales** suit data that grows by multiples. Label them as log and use readable tick values.
- **Equal intervals.** Time on the horizontal axis must be evenly spaced. Missing years squeezed together distort the slope.
- **Same scale across panels** when panels are meant to be compared. Say so if they differ.

## Honest framing

- **Time window.** Show enough history for context. Starting the chart at a low point makes any trend look like growth. If you choose a window, say why.
- **Cumulative totals** only ever go up, which can hide that each period is shrinking. Pair them with per-period values.
- **Per capita or per unit.** Totals across regions of very different sizes mostly show size. Use rates where that is the real question.
- **Area and volume.** Bubbles and icons must scale by area, not by width or radius, or large values look far larger than they are.
- **Annotations.** Mark events that explain jumps, and note changes in definition or tracking.

## Show uncertainty and size

- Add intervals or error bars for estimates from samples, and say what they are (95% confidence interval, standard error, range).
- Show the number of observations behind each bar or point, at least in a note.
- Grey out or flag periods where data is incomplete.
- Do not draw a smooth trend line through a handful of points as if it were a fact.

## Make it readable

- **Title states the finding:** "Refund rate fell in every region after March" is better than "Refund rate by region".
- **Label lines and bars directly** instead of using a distant legend.
- **Colour with purpose:** one highlight colour for what matters, grey for context. Do not rely on red versus green alone; add labels or shapes so colour-blind readers can follow.
- **Remove clutter:** heavy grid lines, borders, shadows, 3D effects, decorative images.
- **Round numbers** in labels to what the reader needs.
- **Source and definition** in a footnote: data source, date range, metric definition.

## A clean default in code

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(8, 4.5))
ax.plot(months, refund_rate, color="#1f4e79", linewidth=2)
ax.set_ylim(0, max(refund_rate) * 1.15)
ax.set_title("Refund rate fell after the March packaging change", loc="left")
ax.set_ylabel("Refunds per 100 orders")
ax.axvline(change_month, color="grey", linestyle="--", linewidth=1)
ax.annotate("Packaging change", xy=(change_month, max(refund_rate)), color="grey")
ax.spines[["top", "right"]].set_visible(False)
ax.grid(axis="y", alpha=0.3)
fig.text(0.01, 0.01, "Source: orders table, Jan to Dec. Test orders excluded.", fontsize=8, color="grey")
fig.tight_layout()
fig.savefig("refund_rate.png", dpi=200)
```

## Review checklist

Run through this for every chart before it is shared:

- Could someone misread the size of a difference because of the axis?
- Would a different, equally reasonable time window tell a different story? If so, show it or mention it.
- Is the sample size or uncertainty visible where it matters?
- Does the title say what the chart shows, and is that claim supported?
- Can it be read in greyscale and by someone with red-green colour blindness?
- Are the source, date range and definitions noted?

If you are building a chart for the user to publish or present, show them the draft and point out any choice that changes how strong the finding looks.
