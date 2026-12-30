---
name: ab-test-readout
description: "Analyzes an A/B test or online experiment and writes the readout: sample ratio mismatch and exposure checks first, then the primary metric with the difference, relative lift and confidence interval, guardrail metrics, and a clear ship, do not ship or inconclusive call without peeking or cherry-picked segments. Use when someone asks \"did my A/B test win\", \"is this lift statistically significant\", how to analyze a split test or experiment results, what sample ratio mismatch means, or whether a 5% lift is enough to ship."
license: MIT
---

# A/B Test Analysis: Read Out an Experiment Result

An experiment is the best tool analysts have for cause and effect, and it is easy to waste. Checking the dashboard daily and stopping when it looks good, hunting through segments for a winner, or ignoring a broken assignment can turn a clean test into a misleading one. This skill reads a test out in the order that protects the result.

## What should exist before the test started

Ask for these. If they were never written, say so in the readout: the result is then weaker.

- The hypothesis and the change being tested.
- One **primary metric**, with its exact definition.
- **Guardrail metrics** that must not get worse (refunds, errors, page speed, complaints).
- The **unit of randomization** (user, session, account, store).
- The **minimum detectable effect** and the sample size or duration computed from it.
- The **stopping rule**: fixed end date or sample size, or a sequential method designed for repeated looks.

If the test is still being planned, help write these first. Do not change the experiment's configuration, traffic split or launch state yourself; that is the user's call.

## Health checks before any result

Look at these before the metric, so the result cannot bias whether you trust the setup.

1. **Sample ratio mismatch.** If the split was meant to be 50/50, compare the actual counts of units in each group with a chi-square test. A very small p-value (many teams use 0.001 as the alarm level) means assignment or logging is broken and the result should not be trusted until the cause is found.
2. **Exposure.** Were units counted when they were assigned, or when they actually saw the change? Counting everyone assigned, including people who never reached the page, dilutes the effect but keeps the comparison fair. Counting only those exposed can be fair too, but only if the control group logs the moment it would have seen the change, in exactly the same way as the treatment group. If only treatment users get an exposure event, the groups are no longer comparable.
3. **Unit match.** If randomization was by user but the metric is per session or per page view, the observations are not independent. Use the delta method or a bootstrap over users for the interval.
4. **Contamination.** Users in both groups, staff traffic, bots, other tests running on the same page.
5. **Timing.** The test should cover whole weekly cycles. Early days may show a novelty effect that fades.

```python
from scipy import stats

control_units, treatment_units = 50_210, 49_890
expected = [(control_units + treatment_units) / 2] * 2
srm = stats.chisquare([control_units, treatment_units], f_exp=expected)
print(f"SRM check p = {srm.pvalue:.6f}")
```

Counts above are hypothetical; they give p of about 0.31, so no alarm. A gap that looks small can still fail: 50,700 against 49,400 (50.6% against 49.4%) gives p below 0.0001. For a split that is not 50/50, set the expected counts to match the planned shares.

## The primary result

Report the difference, the relative lift, and a confidence interval for both.

```python
import math

def two_proportion_ci(conv_a, n_a, conv_b, n_b, z=1.96):
    """Difference in rates (B minus A) with a normal-approximation interval."""
    p_a, p_b = conv_a / n_a, conv_b / n_b
    diff = p_b - p_a
    se = math.sqrt(p_a * (1 - p_a) / n_a + p_b * (1 - p_b) / n_b)
    return p_a, p_b, diff, diff - z * se, diff + z * se

def relative_lift_ci(conv_a, n_a, conv_b, n_b, z=1.96):
    """Relative lift (B / A minus 1) with an interval built on the log of the ratio."""
    p_a, p_b = conv_a / n_a, conv_b / n_b
    log_ratio = math.log(p_b / p_a)
    se = math.sqrt((1 - p_a) / conv_a + (1 - p_b) / conv_b)
    return math.exp(log_ratio) - 1, math.exp(log_ratio - z * se) - 1, math.exp(log_ratio + z * se) - 1

p_a, p_b, diff, low, high = two_proportion_ci(1_510, 50_210, 1_602, 49_890)
lift, lift_low, lift_high = relative_lift_ci(1_510, 50_210, 1_602, 49_890)
print(f"A {p_a:.2%}, B {p_b:.2%}, diff {diff:+.2%} (95% CI {low:+.2%} to {high:+.2%})")
print(f"relative lift {lift:+.1%} (95% CI {lift_low:+.1%} to {lift_high:+.1%})")
```

With these hypothetical counts, B converts at 3.21% against 3.01%: a difference of +0.20 percentage points (95% CI about -0.01 to +0.42) and a relative lift of about +6.8% (95% CI about -0.4% to +14.4%). A "6.8% lift" sounds like a win, but the interval still includes zero, so this test alone cannot say B is better. Always print the interval next to the headline lift.

Do not compute the relative interval by dividing the ends of the difference interval by the control rate: that ignores the uncertainty in the control rate. These normal-approximation intervals suit large samples where conversion counts are not tiny. For rare events or small tests, use an exact or score-based method.

## Traps in the analysis

- **Peeking.** Checking significance repeatedly and stopping at the first good-looking moment raises the false positive rate well above the stated level. Either wait for the planned end, or use a sequential testing method chosen before launch.
- **Switching the primary metric** after seeing results. Report the planned one first, even if another looks better.
- **Segment fishing.** Slicing by country, device and plan until one segment wins. Segment results are exploratory: report them as ideas for a new test, and correct for the number of segments if you report significance.
- **Ignoring guardrails.** A win on sign-ups with a rise in refunds may be a loss.
- **Reading a null as "no effect".** A wide interval that includes zero means the test could not tell. Say how large an effect the data can still rule in or out.
- **Big lift, small sample.** Large relative lifts on small samples tend to shrink on retest. Treat surprising wins with more caution, not less.

## Make the call

Use the interval against the minimum effect that matters:

- **Interval clearly above the threshold, guardrails fine:** evidence supports shipping.
- **Interval above zero but the effect may be smaller than the threshold:** a real but possibly small gain. Weigh it against the cost of the change; it is a judgement call, not an automatic ship.
- **Interval clearly below zero, or a guardrail clearly hurt:** do not ship.
- **Interval includes zero and meaningful effects:** inconclusive. Options are to run longer if the plan allows (and only as the plan allows, not because the result is close), accept the uncertainty, or decide on other grounds.
- **Interval tight around zero:** a well-powered null. The change does not move the metric by any amount that matters, which is a useful result.
- **Health check failed:** no decision until fixed and rerun.

The analyst recommends; the user decides. Do not present "significant" as the same as "worth shipping".

## Readout template

```text
Test:            <name>, <dates>, unit = <user/session/...>
Hypothesis:      <...>
Health checks:   SRM p = <...>; exposure = <...>; contamination = <...>
Primary metric:  A <x>, B <y>, diff <d> (95% CI <l> to <h>); planned threshold <t>
Guardrails:      <metric: result, OK/concern>
Segments:        <exploratory notes, flagged as such>
Recommendation:  ship | do not ship | inconclusive, because <...>
Caveats:         <novelty, seasonality, deviations from the plan>
```
