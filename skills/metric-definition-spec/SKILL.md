---
name: metric-definition-spec
description: "Writes an exact definition for a business or research metric or KPI, with numerator, denominator, unit of analysis, filters, time window, time zone, source tables and caveats, and catches traps like average of ratios versus ratio of totals and denominator drift. Use when someone asks how to calculate conversion rate, churn rate, retention, active users (DAU, MAU) or average order value, when \"two reports show different numbers for the same metric\", or when setting up KPIs or a dashboard."
license: MIT
---

# Define a KPI or Metric Precisely (Conversion, Churn, Retention)

When two teams report different numbers for "conversion rate", both are usually computing correctly from different definitions. A metric is only as useful as its definition is exact. This skill writes that definition down so the number means the same thing every time, to everyone.

## The parts of a definition

Every metric needs all of these. If one is missing, the number is ambiguous.

- **Name and purpose.** What it measures and which decision it informs.
- **Unit of analysis.** Users, sessions, orders, accounts, devices. This choice changes the number more than anything else.
- **Numerator.** What is counted or summed, with the exact event or field.
- **Denominator.** What it is divided by. For a rate, who was eligible to do the thing.
- **Filters and exclusions.** Test accounts, staff, refunds, bots, cancelled orders, free plans.
- **Time window.** Calendar month or rolling 30 days? How long after the first event does the second one count (a 7-day conversion window, for example)?
- **Time zone and cut-off.** Which zone defines "a day"?
- **Attribution.** If an outcome can be credited to more than one thing, which rule applies?
- **Source.** Tables, fields, and the query or code that computes it.
- **Owner and version.** Who maintains it, and when the definition last changed.

## Ratio traps

**Average of ratios versus ratio of totals.** These answer different questions.

Hypothetical example: store A has 10 visits and 5 orders (50%), store B has 990 visits and 99 orders (10%).

- Average of the two store rates: (50% + 10%) / 2 = 30%.
- Ratio of totals: 104 orders / 1,000 visits = 10.4%.

The second describes the business. The first describes a typical store, heavily swayed by tiny ones. Pick on purpose and write which.

```sql
-- Ratio of totals: one rate for the whole business
SELECT SUM(orders) * 1.0 / SUM(visits) AS conversion_rate
FROM store_daily;

-- Average of per-store rates: the typical store
SELECT AVG(orders * 1.0 / NULLIF(visits, 0)) AS avg_store_conversion
FROM store_daily;
```

The `* 1.0` avoids integer division, which some databases apply when both values are whole numbers. `NULLIF` avoids dividing by zero.

**Denominator drift.** If the denominator's definition changes (a new sign-up flow counts people earlier), the rate moves with no change in behavior.

**Mixed grains.** Orders per user computed from an order table joined to a session table can multiply rows. Compute each part at its own grain, then divide.

## Common metrics that need extra care

- **Churn.** Churned in this period divided by customers at the start of the period? Or by the average customer count? Do customers who joined and left within the period count? Is a paused account churned?
- **Retention.** Classic (active on day N exactly) or rolling (active on day N or later)? Measured from sign-up or from first purchase?
- **Active users.** Active means what action? Logging in, or doing the core action? Is "monthly" a calendar month or the last 30 days?
- **Average order value.** Before or after discounts, tax, shipping and refunds?
- **Growth rate.** Month over month, or the same month last year? Compound or simple?

## Pair every metric with a counterweight

A metric pushed alone gets gamed or bent. People optimize what is measured, sometimes at the cost of what was meant. For each main metric, name one guardrail that would show harm: conversion rate with refund rate, response time with resolution rate, sign-ups with first-week activity.

## The definition card

```text
Metric:        <name>
Purpose:       <decision it informs>
Unit:          <users | sessions | orders | ...>
Numerator:     <exact event/field and condition>
Denominator:   <exact population eligible>
Exclusions:    <test, staff, bots, refunds, ...>
Window:        <calendar or rolling; conversion window>
Time zone:     <zone used to cut days>
Source:        <tables, fields, query file>
Guardrail:     <counter-metric>
Caveats:       <known gaps or quirks>
Owner/version: <name, date of last change>
Example:       <a worked calculation with small numbers>
```

## Settle disagreements

When two numbers clash:

1. Write both definitions in the card format side by side.
2. Find the first slot where they differ.
3. Compute both on the same data to show the gap comes from that slot.
4. Ask the metric's owner or the user which definition the decision needs. Do not pick one quietly.

## Check the definition

- A new analyst could compute the number from the card alone.
- The worked example on the card gives the stated result.
- The number reconciles to an existing trusted report, or the difference is explained.
- The user has agreed to the definition before it goes into a dashboard or report.
