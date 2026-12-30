---
name: hypothesis-test-chooser
description: "Picks the statistical test that matches the data and design (t-test, Welch, Mann-Whitney, paired, ANOVA, chi-square, Fisher's exact, McNemar, correlation, regression), checks its assumptions, runs it in Python and reports the effect size and confidence interval in plain words, not only a p-value, with corrections for multiple comparisons. Use when someone asks \"which statistical test should I use\", \"is this difference significant\", how to compare two or more groups, how to interpret a p-value, or whether a correlation is real."
license: MIT
---

# Which Statistical Test Should I Use? Choose and Run It

A significance test answers a narrow question: if there were really no difference, how surprising would data like this be? Picking the wrong test, ignoring how the data was collected, or reporting only the p-value are the usual ways this goes wrong. This skill matches the test to the design and reports what the result means in practice.

## Decide these before looking at results

1. **The claim.** State the null hypothesis (no difference) and the alternative in words.
2. **The unit.** What is one independent observation? A customer, a store, a school? If the same person appears many times, observations are not independent.
3. **Paired or independent.** Are the same units measured twice (before and after), or are the groups different units?
4. **Outcome type.** Continuous number, count, yes or no, category, rank.
5. **Number of groups.** Two, or more than two.
6. **Significance level and direction.** Usually 0.05, two-sided, unless there is a stated reason otherwise. Fix it in advance.
7. **The smallest difference that would matter** in practice. This is what the result will be judged against.

## Match the test

| Outcome | Design | Common choice | Rank-based or exact alternative |
|---|---|---|---|
| Number | Two independent groups | Welch's t-test | Mann-Whitney U |
| Number | Same units, two times | Paired t-test | Wilcoxon signed-rank |
| Number | Three or more groups | One-way ANOVA (Welch version if spreads differ) | Kruskal-Wallis |
| Yes or no | Two groups | Two-proportion z-test or chi-square | Fisher's exact test (small counts) |
| Category | Two category variables | Chi-square test of independence | Fisher's exact test (2 by 2) or its extension for larger tables |
| Yes or no | Same units, two times | McNemar's test | Exact McNemar |
| Two numbers | Association | Pearson correlation | Spearman rank correlation |
| Outcome with several factors | Any | Regression (linear, logistic, count models) | Robust or rank-based regression |

Notes an expert would add:

- Prefer Welch's t-test over the equal-variance version by default. It does not assume the two groups have the same spread and loses little when they do.
- The t-test is about means. With large samples it tolerates non-normal data fairly well, but with heavy skew and small samples, a rank-based test or a bootstrap interval is safer. Note that Mann-Whitney does not test a difference in means.
- For chi-square, a common rule is that expected counts should be at least about 5 in each cell. Below that, use Fisher's exact test.
- If units are clustered (pupils in classes, orders from the same customer), the tests above overstate certainty. Analyze at the cluster level or use a model that accounts for clustering.

## Run it and get an interval

```python
import numpy as np
from scipy import stats

a = np.asarray(group_a, dtype=float)
b = np.asarray(group_b, dtype=float)

result = stats.ttest_ind(a, b, equal_var=False)

diff = a.mean() - b.mean()
va, vb = a.var(ddof=1) / len(a), b.var(ddof=1) / len(b)
se = np.sqrt(va + vb)
dof = (va + vb) ** 2 / (va ** 2 / (len(a) - 1) + vb ** 2 / (len(b) - 1))
t_crit = stats.t.ppf(0.975, dof)
low, high = diff - t_crit * se, diff + t_crit * se

print(f"difference in means: {diff:.2f} (95% CI {low:.2f} to {high:.2f}), p = {result.pvalue:.3f}")
```

The interval uses the same Welch degrees of freedom as the test, so the two agree: the interval excludes zero exactly when p is below 0.05. Recent SciPy versions can also return it with `result.confidence_interval()`; use that to cross-check. Always report the size of the difference and its interval. The interval shows both whether zero is plausible and how large the effect could be.

## What a p-value does not say

- It is not the probability that the null hypothesis is true.
- It is not the probability the result is due to chance.
- A small p-value does not mean a large or important effect. With enough data, tiny differences become significant.
- A large p-value does not show there is no difference. It may mean the sample was too small to tell. Look at the interval: if it includes both zero and large effects, the honest answer is "we cannot tell yet".

## Many comparisons

Testing many segments, metrics or time windows raises the chance of a false positive. Choose a correction before running the tests:

- **Bonferroni:** divide the significance level by the number of tests. Simple, strict.
- **Holm:** a step-down version of Bonferroni that is never less powerful. A good default when any false positive is costly.
- **Benjamini-Hochberg:** controls the expected share of false discoveries. Suited to screening many candidates.

Report how many tests were run in total, including the ones that showed nothing.

## Write the result in plain words

> Group A (120 users) averaged 42.0 minutes and group B (118 users) 38.5 minutes, a difference of 3.5 minutes (95% confidence interval 0.8 to 6.2). Welch's t-test, p = 0.01. The smallest difference that matters for this decision was set at 5 minutes. The interval includes 5 but also much smaller values, so the effect is likely real but may be too small to justify the change.

Numbers above are hypothetical. State the test, the unit, the sample sizes, the effect, the interval, the p-value and what it means against the practical threshold.

## Before you finish

- The test fits the outcome type, the design and the independence of units.
- The significance level, direction and correction were fixed before looking.
- Effect size and interval are reported alongside the p-value.
- If the result will drive a costly or risky decision, suggest the user has a statistician review the design.
