---
name: missing-data-handling
description: "Diagnoses why values are missing (MCAR, MAR, MNAR in plain words) and picks a method that fits the reason: report the gaps, complete-case analysis, missing flags, simple fills or multiple imputation, with a sensitivity check and the silent ways tools drop blanks. Use when a dataset has blanks, NaN or null values, when someone asks \"should I drop rows with missing values or fill them\", how to impute missing data in pandas, or when results might be biased by gaps."
license: MIT
---

# How to Handle Missing Data (Drop, Fill or Impute)

A blank cell is information. Why it is blank decides what you may do with it. Filling every gap with the average is quick, but it can shrink spread, hide a real pattern, and make a result look more certain than it is. This skill finds the reason for the gaps first and then chooses a method.

## Map the gaps first

Before choosing any method, produce three views:

1. **How much is missing per column**, as a count and a percent.
2. **Whether gaps travel together.** If the same rows lack both income and age, one cause probably explains both.
3. **Where gaps cluster.** Break the missing share down by time, source, region or segment. Gaps that start on one date usually point to a system change.

```python
import pandas as pd

def missing_report(df, by=None):
    share = df.isna().mean().mul(100).round(1).rename("pct_missing")
    count = df.isna().sum().rename("n_missing")
    report = pd.concat([count, share], axis=1).sort_values("pct_missing", ascending=False)
    if by is None:
        return report
    by_group = df.drop(columns=[by]).isna().groupby(df[by]).mean().mul(100).round(1)
    return report, by_group

overall, by_month = missing_report(df, by="month")
print(overall)
print(by_month)
```

## Name the reason

Ask the data owner, and look at the pattern. In plain terms there are three broad cases. The data alone cannot prove which one you are in; the pattern and the data owner's knowledge make one more or less likely.

- **Missing by chance** (statisticians call it missing completely at random, MCAR). A random glitch, unrelated to anything that matters. Rare in practice. Dropping these rows costs precision but does not bias the result.
- **Missing for a reason you can see** (missing at random, MAR, a confusing name). Older customers skip the income question more often, and you have age. You can adjust for it using the columns you have.
- **Missing for a reason tied to the value itself** (missing not at random, MNAR). People with very high or very low income skip the income question. No method fully fixes this from the data alone. Say so in the report, and show how the result changes under a few plausible assumptions about the missing values.

Also separate these, which are not really "missing":

- **Not applicable.** No spouse name for a single person. Keep as its own category.
- **Not yet known.** An order that has not shipped has no delivery date. Filter by status instead of filling.
- **Zero recorded as blank.** Some systems leave a blank for zero sales. Only treat blank as zero if the data owner confirms it.

## Choose a method

| Method | When it fits | Cost |
|---|---|---|
| Leave the gaps, report the share | Descriptive work where the gap itself is a finding | None, but some tools drop gaps silently |
| Complete cases only | Little missing, plausibly by chance | Lost rows; bias if the reason is not chance |
| Add a "was missing" flag column | Modelling, when missingness may carry signal | Extra column; still needs a fill value |
| Fill from a rule or another source | A true value exists elsewhere (CRM, earlier record) | Must document the source |
| Simple fill (median, mode, last value) | Small gaps in a column that is not central | Shrinks spread; understates uncertainty |
| Model-based or multiple imputation | Many gaps in important columns, reason is visible in other columns | More work; must be explained |

Rules of thumb that experts follow:

- Never fill the outcome you are trying to predict or compare.
- In modelling, learn any fill values from the training data only, then apply them to the test data. Filling before the split leaks information.
- Forward fill is for things that persist (a customer's plan), not for things that happen (daily sales).
- If one fill method is used, report what share of values it touched.

## Silent handling by tools

Many tools skip missing values without saying so. Know what yours does.

- Averages in most spreadsheet and dataframe tools ignore blanks, so the average is over fewer rows than you think.
- In SQL, `COUNT(column)` skips nulls while `COUNT(*)` does not, and `AVG` ignores nulls.
- Model functions either drop any row with a missing value, which can quietly remove a large share of the data, or stop with an error. Know which yours does.
- Group-by operations may drop rows whose group key is missing. Check the total after grouping.

## Run a sensitivity check

For any result that matters, compute it at least two ways, for example complete cases versus imputed. If the answer holds, say so. If it moves a lot, the missing data is part of the story, and the report must say the result depends on how gaps are treated.

## What to ask the user

- Is any blank actually a zero, a "not applicable" or a "not yet"?
- Is there another source that holds the true value?
- Is it acceptable to drop the affected rows, given who they are?

Do not delete rows or write filled values back into a shared file without the user's OK. Keep the original column and add the filled version as a new column.

## Report it

State in the findings: how much was missing in the key columns, the likely reason, what was done, and whether the main result changed under the sensitivity check.
