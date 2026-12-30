---
name: sql-query-sanity-check
description: "Reviews an analysis SQL query for mistakes that give wrong numbers without any error: join fan-out and duplicate rows, a LEFT JOIN turned into an INNER JOIN by a WHERE filter, NULL traps with NOT IN and COUNT, BETWEEN and date boundary errors, time zones, integer division and DISTINCT used as a patch, then proves the number against a trusted figure. Use when someone shares a SQL query for a report, says \"my SQL total does not match\", \"my join returns duplicate rows\", a result looks too high or too low, or before a SQL number goes into a decision."
license: MIT
---

# Check a SQL Query for Wrong Results (Joins, NULLs, Dates)

The worst SQL bugs do not raise errors. The query runs, returns a tidy number, and the number is wrong. This skill reads a query the way a careful reviewer does, step by step, checking the grain at each stage and testing the result against something known.

## Safety first

- Analysis queries should only read. If a query contains `UPDATE`, `DELETE`, `INSERT`, `DROP`, `TRUNCATE` or `ALTER`, stop and ask the user before running anything.
- On a production database, ask before running heavy queries. Add a `LIMIT` while developing, filter to a short date range, and prefer a replica or warehouse copy if one exists.
- Some warehouses bill by data scanned. Ask the user about cost limits before running a wide query on a large table.

## Read it stage by stage

Break the query into its parts (each CTE or subquery) and for each one write:

1. **Grain.** What does one row of this stage represent?
2. **Expected rows.** Roughly how many rows should it return?
3. **Key.** Which columns should be unique here?

Then run each stage on its own and check those three. Most problems show up at the first stage where the grain is not what you expected.

## Join fan-out

Joining to a table where the key is not unique multiplies rows. Sums and counts then inflate.

```sql
-- Check that the join key is unique on the side you expect
SELECT customer_id, COUNT(*) AS n
FROM customers
GROUP BY customer_id
HAVING COUNT(*) > 1;

-- Compare row counts before and after the join
SELECT COUNT(*) FROM orders;
SELECT COUNT(*) FROM orders o JOIN customers c ON c.customer_id = o.customer_id;
```

If the joined count is higher than expected, aggregate the many side first, then join. Joining two one-to-many tables to the same parent (orders and support tickets to customers) creates a cross product per customer: aggregate each separately.

## LEFT JOIN quietly becoming INNER JOIN

A filter on the right-hand table in `WHERE` removes the rows where the join found nothing, so the LEFT JOIN behaves like an INNER JOIN.

```sql
-- Drops customers with no 2024 orders, which is probably not intended
SELECT c.customer_id, COUNT(o.order_id) AS orders_2024
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_date >= DATE '2024-01-01'
GROUP BY c.customer_id;

-- Keeps every customer, with 0 for those without orders
SELECT c.customer_id, COUNT(o.order_id) AS orders_2024
FROM customers c
LEFT JOIN orders o
  ON o.customer_id = c.customer_id
 AND o.order_date >= DATE '2024-01-01'
GROUP BY c.customer_id;
```

## NULL traps

- `WHERE x = NULL` is never true. Use `IS NULL`.
- `NOT IN (subquery)` returns no rows at all if the subquery returns any NULL. Use `NOT EXISTS` instead.
- `COUNT(column)` skips NULLs; `COUNT(*)` counts rows. Be sure which you mean. After a LEFT JOIN, `COUNT(*)` gives 1 for a customer with no orders, because the unmatched row still exists; count a column from the right-hand table, such as `COUNT(o.order_id)`, to get 0.
- `AVG`, `SUM`, `MIN` and `MAX` ignore NULLs. An average over a column with many NULLs is an average over fewer rows.
- `col <> 'x'` excludes rows where `col` is NULL. Add `OR col IS NULL` if those rows should stay.
- Concatenating with NULL often gives NULL, depending on the database.

## Dates and time

- **BETWEEN with timestamps.** `BETWEEN '2024-01-01' AND '2024-01-31'` misses everything after midnight on the 31st. Use a half-open range: `>= '2024-01-01' AND < '2024-02-01'`.
- **Time zones.** Find out whether timestamps are stored in local time or a universal standard, and which zone the report should use. A day boundary in the wrong zone moves orders between days and months.
- **Week start.** Databases and settings differ on whether weeks start on Sunday or Monday. Check the function's documentation for your database.
- **Incomplete periods.** A query for "this month" run mid-month compared to a full previous month will always look like a drop.

## Arithmetic

- Some databases do integer division when both operands are integers, so `5 / 2` gives `2`. Multiply by `1.0` or cast first. Check your database's rules.
- Dividing by a value that can be zero: wrap the divisor in `NULLIF(x, 0)`.
- Rounding before summing gives a different total than summing before rounding. Round last.

## DISTINCT as a patch

If `SELECT DISTINCT` or `COUNT(DISTINCT ...)` was added "because there were duplicates", find where the duplicates come from. Usually it is a fan-out join. DISTINCT hides the symptom in counts but sums of amounts stay inflated.

## Prove the number

- Compare the result to a trusted figure: a finance report, an admin panel, last month's approved number.
- Hand-check a few rows: pick three customers and compute their values manually from the raw tables.
- Run an edge case: a customer with no orders, an order on the last second of the month.
- Check that segment results add up to the total.

## Report back

Give the user a short review: each problem found, the line it is on, why it changes the number, and the corrected SQL. If the corrected result differs from what was used before, show both numbers and say how much the old one was off.
