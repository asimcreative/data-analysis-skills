# Data Analysis Skills: 18 agent skills for analysts who want a clear question, clean data, fair tests and honest reports

**Data Analysis Skills is a free, open-source collection of 18 agent skills for framing a question, cleaning data, exploring it, testing ideas and reporting findings honestly. Each skill is a SKILL.md file that tells an AI agent the order of work, the traps that quietly change results, and how to check the answer before anyone acts on it. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/data-analysis-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/data-analysis-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/data-analysis-skills/)**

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
| [ab-test-readout](skills/ab-test-readout/SKILL.md) | Reads out an A/B test or online experiment honestly, starting with health checks such as sample ratio mismatch, exposure logging and analysis unit, then the primary metric with a confidence interval, guardrails, and a clear ship, do not ship or keep testing recommendation without peeking or cherry-picked segments. |
| [analysis-question-framing](skills/analysis-question-framing/SKILL.md) | Turns a vague data request into a clear, answerable analysis question tied to a real decision, with the metric, population, time window and the result that would change the plan written down before any data is pulled. |
| [causal-claim-check](skills/causal-claim-check/SKILL.md) | Tests whether a cause-and-effect claim from data holds up, checking confounding, reverse causation, selection, regression to the mean, things that changed at the same time and Simpson's paradox, then suggests a design that gets closer to the cause and wording that matches the evidence. |
| [dataset-provenance-check](skills/dataset-provenance-check/SKILL.md) | Checks where a dataset came from before anyone trusts it, covering who collected it and how, what one row means, which records are missing by design, changes in definitions over time, units, time zones and whether the totals match a trusted source. |
| [exploratory-analysis-plan](skills/exploratory-analysis-plan/SKILL.md) | Runs exploratory data analysis with a plan, moving from the shape of the data to single columns, pairs, segments and time, while keeping a log that separates what was seen from what is only suspected, so patterns found by browsing are not reported as proven. |
| [findings-report-writing](skills/findings-report-writing/SKILL.md) | Writes up analysis findings honestly for a decision maker, with the answer first, key numbers with their bases, how confident we are and why, what the result means for the decision, limits, and null or awkward results kept in. |
| [honest-chart-design](skills/honest-chart-design/SKILL.md) | Picks the chart that fits the comparison being made and builds it so it cannot mislead, with sensible axes, honest time windows, visible uncertainty and sample sizes, direct labels, colour that works for colour-blind readers and a title that states the finding. |
| [hypothesis-test-chooser](skills/hypothesis-test-chooser/SKILL.md) | Picks a statistical test that matches the data and design, checks its assumptions, runs it, and reports the effect size and confidence interval in plain words, not only a p-value, with corrections when many comparisons are made. |
| [messy-data-cleaning](skills/messy-data-cleaning/SKILL.md) | Cleans a messy table step by step with a script and a cleaning log, so every change can be traced, rerun and undone. |
| [metric-definition-spec](skills/metric-definition-spec/SKILL.md) | Writes an exact definition for a business or research metric, with numerator, denominator, unit of analysis, filters, time window, time zone, source tables and known caveats, and catches traps like average of ratios versus ratio of totals. |
| [missing-data-handling](skills/missing-data-handling/SKILL.md) | Diagnoses why values are missing and picks a handling method that fits the reason, from leaving gaps and reporting them to complete-case analysis, missing flags, simple fills and multiple imputation, with a sensitivity check. |
| [outlier-investigation](skills/outlier-investigation/SKILL.md) | Finds unusual values with plots, the interquartile range rule and median-based scores, sorts each one into data error, unit mix-up, test record, process change or real extreme, and decides with the user whether to fix, exclude, cap or keep it. |
| [personal-data-safe-analysis](skills/personal-data-safe-analysis/SKILL.md) | Analyzes data that contains personal information while keeping people safe, by confirming permission and purpose, dropping fields the question does not need, pseudonymizing identifiers with a keyed hash, watching for combinations that re-identify people, suppressing small groups and checking outputs before sharing. |
| [sample-size-planner](skills/sample-size-planner/SKILL.md) | Works out how many people, orders or observations a test or study needs before it starts, from the baseline rate or spread, the smallest effect worth detecting, the significance level and the power, and turns that into a run time from real traffic. |
| [spreadsheet-error-audit](skills/spreadsheet-error-audit/SKILL.md) | Audits a spreadsheet or Excel model for the errors that quietly break totals, such as hardcoded numbers inside formulas, ranges that miss new rows, inconsistent formulas down a column, approximate lookups, numbers stored as text, hidden rows and sheets, filters and broken links, and records each finding with its cell and impact. |
| [sql-query-sanity-check](skills/sql-query-sanity-check/SKILL.md) | Reviews an analysis SQL query for the mistakes that give wrong numbers without any error, such as join fan-out, LEFT JOIN turned into INNER JOIN by a WHERE filter, NULL traps with NOT IN and COUNT, date boundary errors, time zones, integer division and DISTINCT used as a patch. |
| [survey-results-analysis](skills/survey-results-analysis/SKILL.md) | Analyzes survey responses fairly by checking the question wording, who was invited and who answered, handling rating scales, multi-select questions and open-ended comments, applying weights only with known population totals, giving honest margins of error and protecting small groups. |
| [trend-and-seasonality-check](skills/trend-and-seasonality-check/SKILL.md) | Tells a real trend apart from seasonality, calendar effects, incomplete periods, late-arriving data, base effects and noise in time series such as daily sales, weekly sign-ups or monthly traffic, using like-for-like comparisons, smoothing and decomposition. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My manager asked me to look into why sales are down, and I do not know where to start | [analysis-question-framing](skills/analysis-question-framing/SKILL.md) |
| I have a messy CSV export with mixed dates, duplicates and typos in city names | [messy-data-cleaning](skills/messy-data-cleaning/SKILL.md) |
| Our A/B test shows a 6% lift. Can we ship it? | [ab-test-readout](skills/ab-test-readout/SKILL.md) |
| Is the difference between these two groups significant, and which test should I use? | [hypothesis-test-chooser](skills/hypothesis-test-chooser/SKILL.md) |
| My SQL total does not match the finance report | [sql-query-sanity-check](skills/sql-query-sanity-check/SKILL.md) |
| I need to write up my findings for the leadership team | [findings-report-writing](skills/findings-report-writing/SKILL.md) |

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

### What are the main steps of a data analysis?

Frame a question tied to a decision, check where the data came from, clean it with a logged script, explore it, test the ideas that matter, and report the answer with its limits. These skills cover each step, starting with analysis-question-framing.

### Should I remove outliers from my data?

Not by default. First find out whether each one is an entry error, a unit mix-up, a test record or a real extreme, then fix, exclude by a written rule, or keep it, and report the result with and without. The outlier-investigation skill walks through this.

### Does correlation mean causation?

No. A correlation can come from a confounder, reverse causation, selection or chance. A randomized experiment is the strongest way to show cause; the causal-claim-check skill lists the checks and the wording that fits each level of evidence.

### What does a p-value actually tell me?

It says how surprising data like yours would be if there were no real difference. It is not the chance that the result is true, and it says nothing about how large or important the effect is, so always report the effect size and a confidence interval with it.

### How long should I run an A/B test?

Long enough to reach the sample size computed in advance from your baseline, the smallest effect worth detecting, the significance level and the power, rounded up to whole weeks. Stopping early when results look good raises false positives; the sample-size-planner skill shows the calculation.

### How do I clean data without changing the result by accident?

Keep the raw file untouched, do every step in a script, count rows at each step, and get approval before dropping or merging anything. The messy-data-cleaning skill gives the order of work and a cleaning log template.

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
