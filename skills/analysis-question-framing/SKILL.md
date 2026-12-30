---
name: analysis-question-framing
description: "Turns a vague data request into a clear, answerable analysis question tied to a real decision, with the metric, population, time window, kind of question (descriptive, diagnostic, predictive or causal) and the result that would change the plan written down in a one-page brief before any data is pulled. Use when someone says \"look into why sales dropped\", \"find insights in this data\", \"where do I start with this analysis\", gets a vague request from a manager, or starts an analysis without a clear question."
license: MIT
---

# How to Frame a Data Analysis Question

Most wasted analysis starts with a fuzzy question. "Look into churn" can mean ten different studies, and the person asking usually has one decision in mind that they have not said out loud. This skill turns the request into a short written brief that the user agrees to before any data work starts.

## Find the decision behind the request

Ask these before opening any file. If the user cannot answer one, note it as an open point rather than guessing.

1. What decision will this analysis feed? Who makes it, and by when?
2. What are the options on the table? (Keep the price, cut it, test a new one.)
3. What would the decision maker do differently if the answer came out one way or the other? If nothing changes either way, say so politely: the analysis may not be worth doing.
4. What do they already believe, and why? Write it down. It is the hypothesis you will test, and it shows where bias may creep in.
5. How precise does the answer need to be? A rough direction by Friday is a different job from a number that goes into a budget.

## Name the kind of question

Each kind needs different data and a different method. Mixing them is the most common framing error.

| Kind | Asks | Typical method | Watch out for |
|---|---|---|---|
| Descriptive | What happened, how much, how many? | Counts, rates, distributions | Definitions of the metric |
| Diagnostic | Where and when did it change? | Segment breakdowns, time comparisons | Treating a breakdown as a cause |
| Predictive | What will likely happen next? | Forecasts, models with held-out tests | Overfitting, data leaking from the future |
| Causal | Did X make Y change? | Experiments or careful quasi-experiments | Confounding, selection, coincident changes |

If the user wants a causal answer ("did the new checkout raise sales?") but only observational data exists, tell them now. Offer what the data can support and what extra design (a test, a comparison group) would be needed for a causal claim.

## Write the question in one sentence

Use this shape and fill every slot:

```text
For [population], over [time window], how does [metric, defined exactly] differ between [groups or periods], so that we can decide [decision]?
```

Weak: "Why are sales down?"

Better: "For online orders from returning customers, comparing October to the same weeks last year, which product lines and regions account for the drop in revenue, so that we can decide where to focus the November promotion?"

The better version fixes the population, the comparison, the metric and the decision. It also admits that it is diagnostic, not causal.

## Commit to what would change your mind

Before pulling data, write down with the user:

- The expected result and the reason for expecting it.
- What result would surprise them, and what they would do then.
- The threshold that matters in practice. A 0.5% change in conversion might be noise or might be worth millions; only the business context can say which.
- What is out of scope for this round.

This step guards against the analyst, or the stakeholder, moving the goalposts once numbers appear.

## The analysis brief

Produce this and get the user's OK on it. Keep it under one page.

```text
Decision:        <what will be decided, by whom, by when>
Question:        <the one-sentence question>
Kind:            descriptive | diagnostic | predictive | causal
Metric(s):       <name + exact definition, or "to be defined">
Population:      <who or what is included and excluded>
Time window:     <dates, time zone, comparison period>
Data sources:    <tables, files, owners>
Expected result: <current belief and why>
Would change plan if: <result that would flip the decision>
Precision needed:<rough direction | within X | exact>
Out of scope:    <what we will not answer this round>
Deadline:        <date>
Open points:     <unknowns to resolve>
```

## Traps

- **Starting with the data you have.** The available table shapes the question instead of the decision. Ask first, then check if the data fits.
- **Answering a bigger question than asked.** Scope creep feels thorough but delays the decision.
- **Hidden causal wording.** "Driver", "impact", "because of" and "effect" are causal claims. Flag them early.
- **No comparison.** "Revenue was 40,000" means nothing alone. Against what: last year, the target, a control group?
- **Metric left vague.** "Active users" without a definition will produce a fight later. Pin it down or use a metric definition step first.

## Check before moving on

- The user has seen and agreed to the brief.
- Every slot in the question sentence is filled.
- The kind of question matches the data that exists.
- You can name at least one result that would change the decision. If you cannot, ask the user whether the work is still needed.
