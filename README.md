# Data Analysis Skills: 18 agent skills for data analysis: clean messy data, explore it (EDA), pick the right statistical test, read A/B tests and write honest reports

**Data Analysis Skills is a free, open-source collection of 18 agent skills for data analysis: cleaning messy CSV and Excel data, exploratory data analysis (EDA), choosing a statistical test, reading A/B test results, checking SQL queries and spreadsheets, and writing up findings honestly. Each skill is a SKILL.md file that tells an AI agent the order of work, the traps that quietly change results, and how to check the answer before anyone acts on it. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/data-analysis-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/data-analysis-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/data-analysis-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/data-analysis-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/data-analysis-skills --skill analysis-question-framing
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/data-analysis-skills
/plugin install data-analysis-skills@data-analysis-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [ab-test-readout](skills/ab-test-readout/SKILL.md) | Analyzes an A/B test or online experiment and writes the readout: sample ratio mismatch and exposure checks first, then the primary metric with the difference, relative lift and confidence interval, guardrail metrics, and a clear ship, do not ship or inconclusive call without peeking or cherry-picked segments. |
| [analysis-question-framing](skills/analysis-question-framing/SKILL.md) | Turns a vague data request into a clear, answerable analysis question tied to a real decision, with the metric, population, time window, kind of question (descriptive, diagnostic, predictive or causal) and the result that would change the plan written down in a one-page brief before any data is pulled. |
| [causal-claim-check](skills/causal-claim-check/SKILL.md) | Tests whether a cause-and-effect claim from data holds up, checking confounding, reverse causation, selection bias, regression to the mean, coincident changes and Simpson's paradox, then names a stronger design (experiment, difference in differences, regression discontinuity) and wording that matches the evidence. |
| [dataset-provenance-check](skills/dataset-provenance-check/SKILL.md) | Checks a dataset before anyone trusts it: who collected it and how, what one row means (the grain), duplicate keys, coverage gaps, records missing by design, definition changes over time, units, time zones, selection effects and whether totals reconcile to a trusted figure, ending in a provenance card. |
| [exploratory-analysis-plan](skills/exploratory-analysis-plan/SKILL.md) | Runs exploratory data analysis (EDA) with a plan: shape of the data, single columns and distributions, pairs and segments, then time, with an observation log that separates what was seen from what is only suspected, so patterns found by browsing are not reported as proven. |
| [findings-report-writing](skills/findings-report-writing/SKILL.md) | Writes up data analysis findings for a decision maker: the answer first, key numbers with their bases, how confident we are and why, what it means for the decision, limits, and null or awkward results kept in, with a reusable report template. |
| [honest-chart-design](skills/honest-chart-design/SKILL.md) | Picks the chart type that fits the comparison (line, bar, histogram, scatter, slope chart, small multiples) and builds it so it cannot mislead: bars from zero, no dual axes, honest time windows, visible uncertainty and sample sizes, direct labels, colour-blind safe colour and a title that states the finding. |
| [hypothesis-test-chooser](skills/hypothesis-test-chooser/SKILL.md) | Picks the statistical test that matches the data and design (t-test, Welch, Mann-Whitney, paired, ANOVA, chi-square, Fisher's exact, McNemar, correlation, regression), checks its assumptions, runs it in Python and reports the effect size and confidence interval in plain words, not only a p-value, with corrections for multiple comparisons. |
| [messy-data-cleaning](skills/messy-data-cleaning/SKILL.md) | Cleans a messy table with a script and a cleaning log so every change can be traced, rerun and undone: loading safely as text, headers, whitespace, missing value codes, types, date formats, decimal commas, inconsistent categories, duplicates and range checks, with a pandas starter script. |
| [metric-definition-spec](skills/metric-definition-spec/SKILL.md) | Writes an exact definition for a business or research metric or KPI, with numerator, denominator, unit of analysis, filters, time window, time zone, source tables and caveats, and catches traps like average of ratios versus ratio of totals and denominator drift. |
| [missing-data-handling](skills/missing-data-handling/SKILL.md) | Diagnoses why values are missing (MCAR, MAR, MNAR in plain words) and picks a method that fits the reason: report the gaps, complete-case analysis, missing flags, simple fills or multiple imputation, with a sensitivity check and the silent ways tools drop blanks. |
| [outlier-investigation](skills/outlier-investigation/SKILL.md) | Finds outliers with plots, the IQR rule and robust median-based (MAD) scores, sorts each one into entry error, unit mix-up, test record, process change or real extreme, and decides with the user whether to fix, exclude, cap (winsorize) or keep it, reporting results with and without. |
| [personal-data-safe-analysis](skills/personal-data-safe-analysis/SKILL.md) | Analyzes data that contains personal information while keeping people safe: confirming permission and purpose, data minimization, pseudonymizing identifiers with a keyed hash (HMAC), checking quasi-identifiers that re-identify people, suppressing small cells and checking outputs before sharing. |
| [sample-size-planner](skills/sample-size-planner/SKILL.md) | Works out the sample size a test or study needs before it starts, from the baseline rate or standard deviation, the minimum detectable effect, the significance level and the power, then turns it into a run time from real traffic, with Python formulas for proportions, means and survey margins of error. |
| [spreadsheet-error-audit](skills/spreadsheet-error-audit/SKILL.md) | Audits an Excel or Google Sheets workbook or financial model for errors that quietly break totals: hardcoded numbers in formulas, typed-over formulas, SUM ranges that miss new rows, inconsistent formulas, approximate VLOOKUP matches, numbers stored as text, hidden rows and sheets, IFERROR masking and broken links, with a findings log by cell and impact. |
| [sql-query-sanity-check](skills/sql-query-sanity-check/SKILL.md) | Reviews an analysis SQL query for mistakes that give wrong numbers without any error: join fan-out and duplicate rows, a LEFT JOIN turned into an INNER JOIN by a WHERE filter, NULL traps with NOT IN and COUNT, BETWEEN and date boundary errors, time zones, integer division and DISTINCT used as a patch, then proves the number against a trusted figure. |
| [survey-results-analysis](skills/survey-results-analysis/SKILL.md) | Analyzes survey responses fairly: checks question wording, who was invited and who answered, handles Likert rating scales, top-2-box, multi-select questions and open-ended comments with a codebook, applies weights only with known population totals, gives honest margins of error and protects small groups. |
| [trend-and-seasonality-check](skills/trend-and-seasonality-check/SKILL.md) | Tells a real trend apart from seasonality, calendar effects, incomplete periods, late-arriving data, base effects and noise in time series such as daily sales, weekly sign-ups or monthly traffic, using year-over-year and like-for-like comparisons, rolling averages and STL seasonal decomposition. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My manager asked me to look into why sales are down, and I do not know where to start | [analysis-question-framing](skills/analysis-question-framing/SKILL.md) |
| I have a messy CSV export with mixed date formats, duplicates and typos in city names | [messy-data-cleaning](skills/messy-data-cleaning/SKILL.md) |
| Our A/B test shows a 6% lift. Is it significant, and can we ship it? | [ab-test-readout](skills/ab-test-readout/SKILL.md) |
| Which statistical test should I use to compare these two groups? | [hypothesis-test-chooser](skills/hypothesis-test-chooser/SKILL.md) |
| My SQL total does not match the finance report | [sql-query-sanity-check](skills/sql-query-sanity-check/SKILL.md) |
| Sales look down this month. Is that a real drop or just seasonality? | [trend-and-seasonality-check](skills/trend-and-seasonality-check/SKILL.md) |

## Who it is for

For analysts, students, researchers, founders and anyone who works with spreadsheets, SQL or Python and wants numbers they can defend. You get step-by-step methods for the whole job: turning a vague request into a question, checking where data came from, cleaning and handling gaps and outliers, defining metrics, choosing statistical tests, reading A/B tests, judging cause and effect, and writing up results with the limits in plain view. The skills explain the judgement calls, not just the code, so a beginner can follow them and an expert can hold the work to a high bar.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the analysis-question-framing skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What are the steps of data analysis?

Frame a question tied to a decision, check where the data came from, clean it with a logged script, explore it, test the ideas that matter, and report the answer with its limits. These skills cover each step, starting with analysis-question-framing.

### Which statistical test should I use to compare two groups?

It depends on the outcome and the design: Welch's t-test for a numeric outcome in two independent groups, a paired t-test when the same units are measured twice, and a chi-square or Fisher's exact test for yes-or-no outcomes. Whatever the test, report the effect size and a confidence interval, not only the p-value; the hypothesis-test-chooser skill has the full table.

### What does a p-value actually tell you?

It says how surprising data like yours would be if there were no real difference. It is not the chance that the result is true, and it says nothing about how large or important the effect is, so report the effect size and a confidence interval with it.

### How do you handle missing data in a dataset?

First find out why values are missing, because that decides what is safe: dropping rows is fine only when gaps are random, while filling with the mean shrinks spread and can bias results. Check whether the answer changes between methods; the missing-data-handling skill walks through the options.

### Should I remove outliers from my data?

Not by default. First find out whether each one is an entry error, a unit mix-up, a test record or a real extreme, then fix, exclude by a written rule, or keep it, and report the result with and without. The outlier-investigation skill walks through this.

### How long should I run an A/B test?

Until it reaches the sample size computed in advance from your baseline, the smallest effect worth detecting, the significance level and the power, rounded up to whole weeks. Stopping early when results look good raises false positives; the sample-size-planner skill shows the calculation.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/data-analysis-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
