---
name: survey-results-analysis
description: "Analyzes survey responses fairly: checks question wording, who was invited and who answered, handles Likert rating scales, top-2-box, multi-select questions and open-ended comments with a codebook, applies weights only with known population totals, gives honest margins of error and protects small groups. Use when someone shares survey results, customer feedback or a questionnaire export, asks what percent agree, how to analyze Likert scale data, how to calculate a survey margin of error, or how to code open-ended answers."
license: MIT
---

# Analyze Survey Results and Likert Scale Data

A survey tells you what the people who answered said, to the questions as they were worded. Every step from there to "our customers think" needs care. This skill reads the instrument first, checks who is speaking, then summarizes answers in ways that do not overstate them.

## Read the instrument before the numbers

Get the questionnaire as respondents saw it.

- **Exact wording.** Leading or loaded wording ("How much did you enjoy...") shifts answers. Quote the wording in the report.
- **Answer options.** Was there a neutral point, a "don't know", an "other"? Were options in a fixed order? Early options tend to get picked more in some formats.
- **Question order.** Earlier questions can colour later ones.
- **Logic.** Which questions were shown only to some people? Those percentages have a smaller base.
- **Required or optional.** Required questions can produce careless answers; optional ones produce gaps.
- **Mode and timing.** Online, phone, in person, in-app after a purchase. Each reaches different people.

## Who answered

- **Invited versus answered.** Get both counts. The response rate alone does not prove bias, but a low one means you must check who answered.
- **Compare respondents to the population** on what you know about both (region, plan, tenure, age). Big gaps signal that the result may not carry over.
- **Self-selection.** Open links and feedback widgets attract people with strong views, often negative or very positive.
- **Speeders and straight-liners.** Very fast completions and the same answer to every item in a grid may be low-effort responses. Agree a rule with the user before removing any, and report how many were removed.

## Weighting

Weighting makes the sample match the population on chosen traits. Use it only when you have trusted population totals for those traits.

- Weight on a few traits that relate to both answering and the answers.
- Check the spread of weights. A few people with very large weights make results unstable. Report the effective sample size, which falls as weights grow uneven.
- Weighting fixes imbalance on the traits you weighted on. It does not fix bias when the reason people did not answer is linked to their views in ways those traits do not capture.
- Show weighted and unweighted results for the main questions.

## Rating scales

For agree-disagree or 1 to 5 style items:

- Show the full distribution of answers first. Two groups with the same average can have very different spreads.
- "Top 2 box" (share choosing the two highest options) is easy to read. Say which options it includes.
- Averages of ordered categories assume equal steps between options. Many analysts report them anyway; if you do, also show the distribution, and prefer rank-based tests for comparisons.
- Keep "don't know" and "not applicable" out of the scale, and report their share separately.

## Multi-select and open-ended questions

- **Multi-select.** Percents can add to more than 100%. Say whether the base is respondents or responses.
- **Open-ended.** Build a codebook: short labels, a definition and an example quote for each. Code a sample, refine the codebook, then code all. If two people code independently, compare their agreement and settle differences. Report counts per theme, with a few short quotes that show the range of views, not just the most vivid ones.

## Margin of error, honestly

For a proportion from a simple random sample, an approximate 95% margin of error is `1.96 * sqrt(p * (1 - p) / n)`.

```python
import math

def margin_of_error(p, n, z=1.96):
    return z * math.sqrt(p * (1 - p) / n)

# Hypothetical: 62% agree, 400 respondents
print(f"+/- {margin_of_error(0.62, 400):.1%}")
```

This prints about +/- 4.8%, which means roughly 57% to 67% agree, in percentage points. The margin is widest when p is near 50% and narrows toward the ends, and this simple formula is poor when p is close to 0% or 100% or n is small: use a Wilson interval there.

- It covers random sampling error only. It says nothing about bias from who answered or how questions were worded.
- With weights, use the effective sample size instead of the raw count.
- For opt-in samples that were not randomly drawn, a margin of error in the usual sense does not apply. Say so rather than printing one.
- Subgroup margins are wider. A 5-point gap between two small subgroups is often within noise. The margin on a difference between two independent groups is larger than either group's own margin (about 1.4 times when the groups are the same size), so do not call a gap real just because it is bigger than one group's margin.

## Protect respondents

- Do not try to identify individual respondents, and do not link answers to names unless respondents were told and agreed.
- Suppress or merge results for very small groups so no one can be singled out. Agree the minimum group size with the user and their policy.
- Remove names, emails and identifying details from quotes before sharing.

## Report structure

1. Who was asked, how, when, how many answered, and how they compare to the population.
2. Main findings, each with the exact question wording, the base, and the margin where it applies.
3. Differences between groups, only where the gap is larger than noise.
4. Themes from open-ended answers with counts and sample quotes.
5. Limits: coverage, response bias, wording issues.

Share the report with the user for review before it goes to respondents, staff or the public.
