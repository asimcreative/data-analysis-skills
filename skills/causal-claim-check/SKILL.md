---
name: causal-claim-check
description: "Tests whether a cause-and-effect claim from data holds up, checking confounding, reverse causation, selection bias, regression to the mean, coincident changes and Simpson's paradox, then names a stronger design (experiment, difference in differences, regression discontinuity) and wording that matches the evidence. Use when someone asks \"does correlation mean causation\", says X drives Y, the campaign worked or the feature caused the increase, asks how to prove causation from observational data, or before a report claims an impact."
license: MIT
---

# Correlation vs Causation: Check a Cause-and-Effect Claim

"Customers who use the app spend more, so the app makes people spend more." Maybe. Or big spenders are the ones who install the app. Most analyses that people act on contain a causal claim, often hidden in words like "driver" or "impact". This skill spots the claim, runs it past the usual alternative explanations, and picks wording that fits the evidence.

## Spot the claim

Causal words to watch for: caused, led to, drove, driver, impact, effect, because of, thanks to, resulted in, boosted, hurt, works, improves. When you see one, write the claim as "X changed Y" and name X, Y and the population.

## Run the alternatives

For each, ask whether it could produce the same pattern without X causing Y. Write a one-line answer and the evidence.

1. **Confounding.** Does something else drive both X and Y? Customers who are already loyal both open emails and buy more.
2. **Reverse causation.** Could Y cause X? Stores with rising sales get more staff, not the other way round.
3. **Selection.** Did units choose X, or were they chosen for it in a way linked to Y? Volunteers for a training scheme are often already more motivated.
4. **Regression to the mean.** Units picked because they were extreme (worst stores, sickest patients) tend to move toward average next time, with or without any action.
5. **Coincident change.** What else changed at the same time? Season, price, a competitor, a tracking change, a holiday, a news event.
6. **Measurement change.** Did the way Y is counted change when X started?
7. **Chance.** With small numbers or many comparisons, a pattern may be noise.

## Simpson's paradox

A pattern in the total can reverse inside every group when groups are mixed differently. Hypothetical example:

| Segment | Old flow: buyers / visitors | New flow: buyers / visitors |
|---|---|---|
| Mobile | 20 / 800 (2.5%) | 60 / 2,000 (3.0%) |
| Desktop | 100 / 1,000 (10.0%) | 22 / 200 (11.0%) |
| Total | 120 / 1,800 (6.7%) | 82 / 2,200 (3.7%) |

The new flow does better on both mobile and desktop, yet looks worse overall, because it got mostly mobile traffic, which converts less. Always break results down by the main segments and check the mix.

## Sketch the causal picture

Draw a simple diagram in text with arrows from causes to effects, and include the main other factors:

```text
loyalty --> opens email
loyalty --> purchases
opens email --> purchases ?
```

Then use it to decide what to adjust for:

- **Adjust for confounders** (things that affect both X and Y and happen before X).
- **Do not adjust for mediators** (things X changes on the way to Y) if you want the total effect.
- **Do not adjust for colliders** (things caused by both X and Y). Filtering on them creates a false link. Example: looking only at customers who contacted support, where both a bug and a big order can cause contact.

## Designs that get closer to the cause

Roughly from strongest to weakest, with the assumption each one rests on. The order is a guide, not a law: a well-checked quasi-experiment beats a broken randomized test.

| Design | Idea | Key assumption to check |
|---|---|---|
| Randomized experiment | Chance decides who gets X | Randomization and logging worked |
| Difference in differences | Compare change over time in a treated group to an untreated one | Both groups were on parallel paths before |
| Regression discontinuity | Compare units just above and below a cut-off that decides X | Units cannot game the cut-off |
| Interrupted time series | Look for a break in a long, stable series at the change | Nothing else changed at that moment |
| Matching or regression adjustment | Compare similar units with and without X | All important confounders are measured |
| Simple before and after | Compare the period before X to the period after | Usually too weak alone |

If the stakes are high and a randomized test is possible, recommend it before any of the others.

## Match the words to the evidence

| Evidence | Fair wording |
|---|---|
| Correlation only | "X and Y move together" / "is associated with" |
| Adjusted observational analysis | "After accounting for A and B, X is associated with ..." |
| Quasi-experiment with checks passed | "The evidence suggests X increased Y by about ..." |
| Randomized experiment | "X caused an increase in Y of ... (interval ...)" |

## Deliver

- The claim, restated.
- Each alternative explanation with a verdict: ruled out, possible, or likely, and why.
- The strongest design available with the current data, and one that would settle it.
- Rewritten wording for the report.

If the claim is going into a decision with real money or people at stake, tell the user plainly how strong the evidence is, and do not soften a weak result to fit what they hoped.
