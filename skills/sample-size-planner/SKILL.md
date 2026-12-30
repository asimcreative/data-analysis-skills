---
name: sample-size-planner
description: "Works out the sample size a test or study needs before it starts, from the baseline rate or standard deviation, the minimum detectable effect, the significance level and the power, then turns it into a run time from real traffic, with Python formulas for proportions, means and survey margins of error. Use when someone asks \"how big a sample do I need\", \"how long should I run my A/B test\", what minimum detectable effect or statistical power means, or whether their survey or test is big enough."
license: MIT
---

# Sample Size Calculator for A/B Tests and Surveys

A test that is too small cannot tell a real effect from noise, and its "no difference" result is worthless. A test that is far too large wastes time and traffic. The size depends on four inputs that the user must choose, not on a rule of thumb. This skill gathers those inputs, computes the size, converts it to calendar time, and explains the trade-offs.

## The four inputs

1. **Baseline.** For a yes-or-no outcome, the current rate (say 3% of visitors buy). For a numeric outcome, the current standard deviation. Get it from recent, comparable data, not from a hopeful guess.
2. **Smallest effect worth detecting.** The minimum detectable effect: the smallest change that would justify acting on. This is a business judgement. Ask the user what lift would make the change worth its cost.
3. **Significance level.** The false positive rate you accept, commonly 5% two-sided.
4. **Power.** The chance of detecting the effect if it truly is that size, commonly 80%; 90% for costly decisions.

Also confirm the **unit** (user, account, store) and the **split** between groups.

## Compute it

The standard normal-approximation formulas, using only the Python standard library:

```python
from math import ceil, sqrt
from statistics import NormalDist

def n_per_group_proportions(p1, p2, alpha=0.05, power=0.8):
    """Units per group to detect a change from rate p1 to rate p2."""
    z_a = NormalDist().inv_cdf(1 - alpha / 2)
    z_b = NormalDist().inv_cdf(power)
    p_bar = (p1 + p2) / 2
    top = z_a * sqrt(2 * p_bar * (1 - p_bar)) + z_b * sqrt(p1 * (1 - p1) + p2 * (1 - p2))
    return ceil(top ** 2 / (p1 - p2) ** 2)

def n_per_group_means(sd, diff, alpha=0.05, power=0.8):
    """Units per group to detect a difference in means, equal spread assumed."""
    z_a = NormalDist().inv_cdf(1 - alpha / 2)
    z_b = NormalDist().inv_cdf(power)
    return ceil(2 * (z_a + z_b) ** 2 * sd ** 2 / diff ** 2)

print(n_per_group_proportions(0.03, 0.033))  # baseline 3%, detect a 10% relative lift
print(n_per_group_means(sd=20, diff=5))
```

With these hypothetical inputs, the first line gives 53,211 visitors per group (about 106,400 in total) to detect a move from 3.0% to 3.3%, and the second 252 per group to detect a 5-unit difference when the standard deviation is 20. Rerun with the user's own numbers.

## How the inputs pull on the size

- **Halving the effect** you want to detect roughly quadruples the sample. This is the lever that matters most.
- **Low baseline rates** need much larger samples for the same relative lift.
- **Higher power** or a **stricter significance level** both raise the size.
- **Uneven splits** (90/10) need more total units than 50/50 for the same power.
- **Clustered units** (randomizing stores but measuring customers) need more, because customers in one store are alike. Inflate the size using the design effect, which depends on cluster size and how alike units within a cluster are, or ask a statistician.

## Turn it into calendar time

1. Take the total units needed (per group times the number of groups).
2. Divide by eligible units per day, from real recent traffic, counting only those who would enter the test.
3. Round up to whole weeks, so every weekday is covered equally. Many teams also set a minimum of one or two full weeks to see past novelty.
4. If the run time is too long, discuss options with the user: test a bolder change (bigger expected effect), use a metric closer to the change, accept lower power, or decide not to test.

Do not plan to stop early when results look good. If early stopping is needed, choose a sequential testing method before launch.

## Surveys and estimates

When the goal is to estimate one proportion rather than compare two, the question becomes how precise the estimate must be. For a simple random sample, the size for a margin of error `m` at 95% is about `1.96^2 * p * (1 - p) / m^2`. Using `p = 0.5` gives the most cautious size: for a margin of plus or minus 5 points that is `1.96^2 * 0.25 / 0.05^2`, about 385 completed responses, and for 3 points about 1,068. For small populations a finite-population correction lowers it. Remember that the response rate determines how many people you must invite, and that bias from who answers is not fixed by a larger sample.

## Traps

- **Choosing the effect size to fit the traffic.** Saying "we can detect 15%" because that is what the traffic allows, when 3% is what matters, just guarantees an inconclusive test. State the real minimum and the honest run time.
- **Post-hoc power.** Computing power after a test from the observed effect adds nothing beyond the p-value. Use the confidence interval to say what the test could rule out.
- **Baseline from a different season** or a different population than the test will see.
- **Ignoring multiple metrics or groups.** If several primary comparisons will be tested with a correction, the size must be computed at the corrected level.

## Deliver to the user

```text
Outcome and unit:     <metric>, randomized by <unit>
Baseline:             <rate or sd>, from <source and period>
Minimum effect:       <absolute and relative>, chosen because <reason>
Alpha / power:        <0.05 two-sided> / <0.8>
Size needed:          <n per group>, <total>
Eligible traffic:     <units per day>
Run time:             <days, rounded to whole weeks>
Risks:                <clustering, seasonality, other tests>
```

Ask the user to confirm the minimum effect and run time before anything is launched. The decision to start a test, and any change to live traffic, belongs to them.
