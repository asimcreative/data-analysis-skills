---
name: findings-report-writing
description: "Writes up data analysis findings for a decision maker: the answer first, key numbers with their bases, how confident we are and why, what it means for the decision, limits, and null or awkward results kept in, with a reusable report template. Use when someone asks to write up results, summarize an analysis, write an executive summary, insights report or data memo, \"present my findings to leadership\", or explain analysis results to a manager or client."
license: MIT
---

# Write a Data Analysis Report and Executive Summary

The report is the only part of the analysis most people will see. If it buries the answer, overstates certainty or drops the inconvenient result, the work behind it does not matter. This skill writes a short report that puts the answer first, shows how sure we are, and keeps the limits in plain view.

## Know the reader

Ask the user before writing:

- Who will read it, and how much time will they give it?
- What decision are they making, and what do they already believe?
- How much detail on method do they want? A board wants two lines; a fellow analyst wants the query.
- Will it be forwarded or published? If so, check what can be shared, and remove personal or confidential data.

## Structure

1. **Answer.** One to three sentences that answer the question asked. If the answer is "we cannot tell yet", say that first.
2. **Key numbers.** Three to five, each with its base and comparison.
3. **Confidence.** How sure, and the main reason for any doubt.
4. **What it means for the decision.** Options and what the evidence favours. Keep the recommendation separate from the findings.
5. **How we got here.** Data, period, method, in a short paragraph.
6. **Limits.** What could make this wrong, and what was not looked at.
7. **Next steps.** What would raise confidence, with rough effort.
8. **Appendix.** Definitions, full tables, queries, the cleaning log.

## Numbers that do not mislead

- **Give the base.** "Up 40%" from 5 to 7 customers is a different story from 5,000 to 7,000. Show counts next to percents.
- **Absolute and relative.** "Risk rose from 2% to 3%" (one point) and "risk rose 50%" are both true; give both.
- **Percent versus percentage points.** A rate moving from 10% to 12% is up 2 percentage points, or 20%.
- **Round to what matters.** 12.3% not 12.3456%. Too many digits suggest precision you do not have.
- **Same denominator throughout,** or say when it changes.
- **Intervals or ranges** for estimates. "About 8% (likely between 6% and 10%)" is more honest than "8.0%".

## Say how sure you are

Use consistent words and tie each to evidence. One workable scale:

| Wording | Use when |
|---|---|
| "The data shows" | Direct count or measure from reliable data, no inference |
| "Strong evidence that" | Experiment or several independent checks agree |
| "The evidence suggests" | Consistent pattern, some alternative explanations remain |
| "Possibly" / "one explanation is" | Pattern seen once, or only in exploration |
| "We cannot tell" | Interval spans meaningful effects in both directions, or data too thin |

Avoid causal words ("drove", "caused", "impact") unless the design supports them.

## Keep the awkward parts in

- **Null results.** "The new onboarding made no detectable difference to 30-day retention" is a finding. It saves the next team from repeating the test.
- **Results against the hoped-for answer.** Report them with the same prominence as the rest.
- **Changes from the plan.** If the metric, period or method changed after the work started, say so and why.
- **What was dropped.** Rows excluded, outliers handled, segments not analyzed.

## Separate fact, inference and opinion

Mark which is which, so the reader can disagree with your interpretation without doubting your numbers.

- Fact: "Refunds in the North region were 9% of orders in Q2, versus 4% elsewhere."
- Inference: "Most of the gap comes from one store, which suggests a local cause."
- Recommendation: "Audit that store's packing process before changing the national policy."

## Template

```text
Title: <the finding, as a sentence>

Answer
<1 to 3 sentences>

Key numbers
- <metric>: <value> (<base>, vs <comparison>)
- ...

How sure we are
<level + main reason for doubt>

What this means for <decision>
<options and what the evidence favours>

How we got here
<data source, period, method in brief>

Limits
- <...>

Next steps
- <action, effort, what it would settle>
```

## Before it goes out

- Read the answer section alone. Does it stand on its own and match the numbers below it?
- Check every number against the analysis output, including rounding.
- Ask someone, or the user, to read it for one minute and say back the main point.
- Confirm no personal or confidential data is in tables, quotes or screenshots.
- Do not send, post or publish the report yourself. Give the final draft to the user and let them share it.
