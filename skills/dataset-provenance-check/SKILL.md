---
name: dataset-provenance-check
description: "Checks a dataset before anyone trusts it: who collected it and how, what one row means (the grain), duplicate keys, coverage gaps, records missing by design, definition changes over time, units, time zones, selection effects and whether totals reconcile to a trusted figure, ending in a provenance card. Use when you receive a new CSV, export, database table or third-party dataset, when \"my numbers do not match the report\", when asked to validate or sanity-check data quality, or before building analysis on data you did not collect."
license: MIT
---

# Check Where a Dataset Came From Before You Trust It

A clean-looking file can still be the wrong data. It may cover only some customers, use a changed definition halfway through, or count each order twice because of how it was exported. This skill is the short investigation an experienced analyst does before computing anything, and it ends with a one-page provenance card.

## Questions for the person who supplied the data

Ask these in plain words. Many answers only the data owner knows.

- **Origin.** Which system produced it? Was it typed by people, logged by software, bought from a vendor or scraped?
- **Extraction.** Who exported it, when, and with what query, filter or report setting? Ask for the query if there is one.
- **Purpose.** Why was it collected in the first place? Data collected for billing will be careful about money and careless about everything else.
- **Coverage.** Which people, products, regions or dates should be in it? Which are left out on purpose (test accounts, refunds, staff)?
- **Changes.** Did tracking, forms, definitions or systems change during the period? Migrations and redesigns create sudden jumps that look like real events.
- **Known problems.** Outages, backfills, duplicates, late-arriving records?

## Find the grain

The grain is what one row stands for: one order, one order line, one customer per day, one survey response. Most wrong totals come from a wrong guess about grain.

1. Write down what you think one row is.
2. Pick the columns that should identify a row uniquely.
3. Test it.

```python
import pandas as pd

df = pd.read_csv("orders.csv", dtype=str, keep_default_na=False)
key = ["order_id", "line_number"]

print("rows:", len(df))
print("unique keys:", len(df.drop_duplicates(subset=key)))

dupes = df[df.duplicated(subset=key, keep=False)].sort_values(key)
print(dupes.head(20))
```

If the counts differ, the grain is not what you thought, or there are true duplicates. Look at the duplicate rows side by side before deciding which.

## Check coverage and gaps

- Count rows per day, week or month. Missing days, sudden drops to zero and sharp step changes are the first things to explain.
- Count rows per category that should always be present (each store, each region). A store with no rows for a month is a data question before it is a business one.
- Check the minimum and maximum date. Exports often stop at a row limit or cut off at a time zone boundary.
- Look for the last few days being low. Many systems fill in late records over days or weeks.

## Reconcile to a trusted number

Find one figure that someone already trusts: the revenue in the finance report, the user count in the admin panel, the headcount from HR. Recompute it from the dataset using the same definition.

- If it matches, record the match and the definition used.
- If it is off, find out why before going on. Typical reasons: different time zone, tax or shipping included or not, refunds netted or not, test accounts, a filter in the export.
- A small, explained difference is fine. An unexplained one is a stop sign.

## Units, codes and time

- Currency and whether amounts are in cents or whole units.
- Time zone of every timestamp column, and whether it is stored as local time or as a universal time standard.
- Codes and their meanings (status 3 = cancelled?). Ask for the lookup table rather than guessing.
- Free-text fields that hide structured values, like "N/A", "unknown", "-" or "0" used for missing.

## Selection effects

Ask who could not appear in this data:

- Only people who finished a sign-up, so anyone who quit is invisible.
- Only customers still active, so those who left are gone (survivorship).
- Only people who opted in to tracking or answered a survey.
- Only records that passed a validation rule, so errors were dropped before you saw them.

Each of these changes which questions the data can answer. Write them down.

## The provenance card

```text
Dataset:        <file or table name, version or export date>
Source system:  <where it came from>
Extracted by:   <person>, on <date>, using <query/report/filter>
Grain:          one row = <...>; unique key = <columns>; verified: yes/no
Coverage:       <dates, regions, products>; known exclusions: <...>
Definitions:    <key columns and what they mean, with units>
Time zone:      <...>
Reconciled to:  <trusted figure>; result: <match / off by X because ...>
Known issues:   <gaps, changes, backfills, duplicates>
Selection:      <who cannot appear in this data>
Open questions: <for the data owner>
```

## Before you go further

- Do not fix anything in the source system or the shared file yourself. Report problems to the user and the data owner.
- If the dataset has personal data, confirm the user is allowed to analyze it for this purpose before you continue.
- Share the provenance card with the user and say plainly which questions the data can and cannot support.
