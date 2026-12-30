---
name: exploratory-analysis-plan
description: "Runs exploratory data analysis (EDA) with a plan: shape of the data, single columns and distributions, pairs and segments, then time, with an observation log that separates what was seen from what is only suspected, so patterns found by browsing are not reported as proven. Use when someone asks to explore a dataset, do EDA in pandas, Excel or SQL, \"find patterns or insights in this data\", get a first look at new data, profile a table, or wants an EDA checklist."
license: MIT
---

# Exploratory Data Analysis (EDA) Plan and Checklist

Exploration is for finding good questions, not for proving answers. If you slice a dataset enough ways, something will look interesting by chance. A careful explorer works in a set order, writes down what they see as they go, and labels every pattern as an observation to be tested, not a conclusion.

## Before you start

- Have the question brief, or at least a sentence on what decision this feeds. Exploration without a purpose never ends.
- Know the grain (what one row is) and that the totals reconcile to a trusted figure. If not, do that first.
- Agree with the user on a time box. "Two hours, then we decide what to test" is a good default for a first pass.
- If the dataset is large, work on a random sample for speed, and keep the full set for confirming.

## Pass 1: shape

Answer in a few lines:

- Number of rows and columns, and the date range.
- Column types, and which ones are identifiers, categories, numbers, dates or free text.
- Missing share per column.
- Number of distinct values per category column. A "country" column with 900 values needs cleaning; one with 1 value is useless.

## Pass 2: one column at a time

For every column that matters to the question:

- **Numbers.** Look at a histogram, not just the mean. Note skew, spikes at round numbers, a pile of zeros, and the gap between mean and median. A mean far above the median says a few large values drive it.
- **Categories.** Sorted frequency table. How many categories hold most of the rows? Is there a big "unknown" or "other"?
- **Dates.** Counts per day or week. Gaps, weekly cycles and step changes.
- **Text.** Read 20 random values. Look for structured data hiding in free text.

## Pass 3: pairs and segments

- Scatter plots or binned averages for pairs of numeric columns that the question cares about. Look for curves and clusters, not only straight lines.
- The outcome broken down by each main segment (region, channel, plan, new versus returning).
- Cross-tabs for pairs of categories.
- Watch for mix effects: an overall rate can move only because the share of segments changed, while every segment stayed the same. Always compare the overall number to the per-segment numbers.

## Pass 4: time

- Plot the main metric over time at the right grain, with known events marked (launches, price changes, holidays, outages).
- Compare like periods: same weekday, same season.
- Check the most recent period is complete before reading anything into it.

## Keep an observation log

Write each finding as it appears, in this form, so later you can tell what you checked and what you only noticed:

```text
# | Observation (what the data shows) | Evidence (chart, table, number) | Possible explanations | Status
1 | Refund rate in region North is about twice other regions in Q2 | table_refunds_by_region | real issue; one store; data error | to check
2 | Order value has a spike at exactly 100 | histogram_order_value | minimum-order rule; default value | confirmed: default value in old form
```

Status is one of: to check, confirmed, ruled out, or test needed.

## Do not oversell exploration

- **Many looks, some will lie.** If you compare 20 segments, one may differ "significantly" by chance alone. A pattern found by browsing is a hypothesis.
- **Confirm on other data.** Test the hypothesis on a later period, a held-out sample, or with an experiment. If you split the data at the start, keep the held-out part untouched until then.
- **Note the paths not taken.** Record what you looked at that showed nothing. It stops others from repeating it and shows the true number of comparisons.

## Common slips

- Reading only averages and missing that the distribution has two humps.
- Using default chart bins that hide the real shape. Try two or three bin widths.
- Letting a tool's automatic profile replace thinking. It lists numbers; it does not say which ones matter.
- Treating correlation in a scatter plot as a cause.

## Hand back to the user

At the end of the time box, deliver:

1. A short summary of the data's shape and quality issues found.
2. The top three to five observations, each labelled as confirmed or to be tested.
3. A proposed next step for each: a test, a deeper cut, or a question for the data owner.

Ask the user which observations to pursue before spending more time.
