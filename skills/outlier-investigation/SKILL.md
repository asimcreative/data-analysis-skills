---
name: outlier-investigation
description: "Finds outliers with plots, the IQR rule and robust median-based (MAD) scores, sorts each one into entry error, unit mix-up, test record, process change or real extreme, and decides with the user whether to fix, exclude, cap (winsorize) or keep it, reporting results with and without. Use when a dataset has extreme values, spikes or strange records, when someone asks \"should I remove outliers\", how to detect outliers in Python, or when one value seems to drive the whole result."
license: MIT
---

# Detect and Handle Outliers Before Removing Them

An outlier is a question, not a verdict. The strange value might be a typing error, a price entered in cents, a test account, or your best customer. Deleting it because it looks odd can remove the most important fact in the dataset. This skill finds unusual values, explains them, and only then decides what to do.

## Look before you compute

Plot the column first: a histogram or box plot for one variable, a scatter plot for two, a line over time for anything dated. Your eye will catch things that a single rule misses, like a cluster of values at exactly 9999 or a sudden level shift.

Then check values against known limits from the real world: an age of 200, a negative quantity on a sale, a delivery date before the order date. These are impossible, not just unusual, and they are almost always errors.

## Flag candidates with a rule

Use rules to make a list for review, not to delete.

- **Interquartile range rule.** Flag values below Q1 minus 1.5 times the IQR or above Q3 plus 1.5 times the IQR. Simple and common. On skewed data like income or order value it flags many real values on the high side.
- **Median-based score.** Distance from the median divided by the median absolute deviation. Less affected by the outliers themselves than the mean and standard deviation, which get pulled toward the extremes they are meant to detect.
- **Within-group checks.** A 5,000 order is normal for a wholesale account and odd for a retail one. Flag relative to the group.
- **Ratio checks.** Revenue per item, minutes per session. A normal-looking total can hide an impossible ratio.

```python
import pandas as pd

def flag_outliers(s, threshold=3.5):
    """Flag values far from the median, scaled by the median absolute deviation."""
    s = pd.to_numeric(s, errors="coerce")
    median = s.median()
    mad = (s - median).abs().median()
    if mad > 0:
        score = 0.6745 * (s - median) / mad
    else:
        # Over half the values equal the median (many zeros, say): fall back to the mean absolute deviation.
        mean_ad = (s - median).abs().mean()
        if mean_ad == 0:
            return pd.Series(False, index=s.index)
        score = (s - median) / (1.253314 * mean_ad)
    return score.abs() > threshold

df["amount_flag"] = df.groupby("customer_type")["amount"].transform(flag_outliers)
review = df[df["amount_flag"]].sort_values("amount", ascending=False)
```

The 0.6745 factor makes the score comparable to a standard score for normal data, and 3.5 is a widely used review cut-off. Treat both as starting points, not laws. When more than half the values are identical, the median absolute deviation is zero and the usual score divides by zero; the fallback uses the mean absolute deviation (scaled by 1.253314 for the same reason) instead of flagging every value that differs from the median. Run it within groups, as above, only when each group has enough rows (a few dozen at least) for a median to mean something.

## Explain each one

Sort every flagged value into one of these, and write the evidence next to it:

| Type | Clues | Usual action |
|---|---|---|
| Entry error | Extra zero, swapped digits, impossible value | Fix from the source if possible, else exclude |
| Unit or currency mix-up | Value is about 100 or 1,000 times the typical one | Convert, after confirming with the data owner |
| Test, staff or bot record | Internal email domain, repeated patterns, odd hours | Exclude by a written rule |
| Process change | Many values shift together from one date | Split the period; it is not an outlier problem |
| Real extreme | Checks out in the source | Keep; analyze separately or use methods that resist extremes |

## Decide with the user

Options, from least to most invasive:

1. **Keep all values and use statistics that resist extremes.** Medians, trimmed means, rank-based tests.
2. **Report with and without.** Show the main result both ways. If it flips, the outliers are the story.
3. **Cap (winsorize).** Pull extremes in to a set percentile. Keeps the row, limits its pull. Say which percentile.
4. **Exclude by rule.** Only with a written rule that would be applied the same way to any data, ideally set before seeing how it changes the answer.
5. **Correct the value.** Only with evidence from the source.

Get the user's OK before excluding or changing any value, and never change the source data. Record the decision in the cleaning log.

## Traps

- **Choosing the rule after seeing the result.** If removing outliers is what makes the effect significant, that is a red flag, not a finding.
- **Trimming in rounds.** Remove the extremes, recompute, find new extremes, remove again. This eats real data. Apply a rule once.
- **Removing the business.** In sales, a few large customers can carry most of the revenue. Excluding them answers a different question.
- **Ignoring low outliers.** Zeros and tiny values can be just as wrong as huge ones, and they hide more easily.
- **Treating time spikes as noise.** A one-day spike may be a campaign, an outage recovery or a double import. Find out which.

## Report it

List how many values were flagged, how they were classified, what was done with each class, and the main result with and without them.
