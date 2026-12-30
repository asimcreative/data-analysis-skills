---
name: messy-data-cleaning
description: "Cleans a messy table with a script and a cleaning log so every change can be traced, rerun and undone: loading safely as text, headers, whitespace, missing value codes, types, date formats, decimal commas, inconsistent categories, duplicates and range checks, with a pandas starter script. Use when someone asks to clean a CSV or Excel file, \"clean this data in Python\", fix messy data, standardize names, cities or dates, remove duplicates, or prepare data for analysis."
license: MIT
---

# Data Cleaning: Clean a Messy CSV or Excel File Step by Step

Cleaning is where analysts quietly change the answer. Every row dropped, every category merged and every date parsed is a choice. This skill does the work in a fixed order, keeps the raw file untouched, and writes a log that lets anyone see what changed and why.

## Ground rules

- **The raw file is read-only.** Save the cleaned version under a new name. Never overwrite the original, and never edit a shared source without the user's OK.
- **Script it.** Every change lives in code that can be rerun on next month's export. Hand edits in a spreadsheet cannot be checked or repeated.
- **Count rows at every step.** If a step changes the row count, the log says how many and why.
- **Ask before dropping data.** Removing rows or columns, merging categories and filling blanks are decisions for the user. Propose them; do not just do them.

## Order of work

1. **Load everything as text.** Automatic type guessing destroys data: leading zeros vanish from IDs and postal codes, long numbers turn into scientific notation, and some text values get read as dates. Load as strings, then convert on purpose.
2. **Fix the headers.** Strip spaces, make them lowercase with underscores, and make them unique. Keep a map from old to new names.
3. **Trim and normalize text.** Remove leading and trailing spaces, repeated inner spaces and non-breaking spaces. Decide on letter case per column.
4. **Mark missing values explicitly.** List every placeholder used for missing in this file ("", "NA", "N/A", "-", "null", "none", "?") and convert those to a real missing value. Ask about "0": it may be a true zero or a blank in disguise.
5. **Convert types.** Numbers, dates, booleans. Count how many values fail to convert and look at them before forcing them to missing.
6. **Standardize categories.** Build an explicit mapping table ("Lahore", "lahore ", "LHR" to "Lahore"). Show it to the user. Leave unmapped values visible rather than lumping them into "Other" silently.
7. **Handle duplicates.** Decide what counts as a duplicate (same key, or same everything). Exact copies from an export glitch can go. Two orders with the same amount on the same day may both be real.
8. **Check ranges and rules.** Ages between 0 and 120, end dates after start dates, totals equal to the sum of parts, percentages between 0 and 100.
9. **Reconcile.** Compare row counts and key totals to the raw file and to a trusted figure. Explain every gap.

## Traps that change results

- **Ambiguous dates.** "03/04/2024" is March 4 in some countries and April 3 in others. Check a value where the day is above 12 to learn the format, and ask the user which format the source uses. Never let a parser guess row by row.
- **Decimal comma.** "1.234,50" and "1,234.50" are the same amount written two ways. Find out the convention before converting.
- **Currency and units mixed in one column.** Split them out, then convert with a rate or factor the user supplies.
- **Text encoding.** Garbled accented letters or Urdu text usually means the file was read with the wrong encoding. Try UTF-8 first and ask where the file came from.
- **Spreadsheet auto-conversion.** If the file passed through a spreadsheet, IDs may already be damaged. Compare against the source system if possible.
- **Trailing summary rows.** Exports often end with a "Total" row that doubles every sum.

## A safe starting script

```python
import pandas as pd

RAW = "data/raw/customers_2024-06.csv"
OUT = "data/clean/customers_2024-06.csv"
MISSING = {"", "na", "n/a", "-", "null", "none", "?"}

log = []

def note(step, before, after, detail=""):
    log.append({"step": step, "rows_before": before, "rows_after": after, "detail": detail})

df = pd.read_csv(RAW, dtype=str, keep_default_na=False, encoding="utf-8")
n = len(df)
note("load", n, n, f"{df.shape[1]} columns")

df.columns = [c.strip().lower().replace(" ", "_") for c in df.columns]

for col in df.columns:
    df[col] = df[col].str.replace("\u00a0", " ").str.strip().str.replace(r"\s+", " ", regex=True)
    df.loc[df[col].str.lower().isin(MISSING), col] = pd.NA

amount = pd.to_numeric(df["amount"], errors="coerce")
bad = df.loc[amount.isna() & df["amount"].notna(), "amount"]
note("amount to number", n, n, f"{len(bad)} values failed: {bad.unique()[:10].tolist()}")
df["amount"] = amount

dates = pd.to_datetime(df["signup_date"], format="%d/%m/%Y", errors="coerce")
bad = df.loc[dates.isna() & df["signup_date"].notna(), "signup_date"]
note("signup_date to date", n, n, f"{len(bad)} values failed: {bad.unique()[:10].tolist()}")
df["signup_date"] = dates

before = len(df)
df = df.drop_duplicates()
note("drop exact duplicates", before, len(df))

pd.DataFrame(log).to_csv("data/clean/cleaning_log.csv", index=False)
df.to_csv(OUT, index=False)
```

The explicit `format` on the date line is deliberate. Change it to match what the user confirms. `errors="coerce"` turns anything that does not fit into a missing value without a warning, which is why each conversion logs the values that failed: read them before moving on. `"\u00a0"` is the non-breaking space, which often arrives from web pages and is left in place by spreadsheet TRIM functions and some other tools; replacing it by name makes the step explicit. Note that `pd.to_numeric` reads "1.234" as one point two three four, so check the decimal convention (see the traps above) before this step.

## The cleaning log

Keep it next to the output and share it with the result.

```text
Step | Rows before | Rows after | What changed | Why | Approved by
-----|-------------|------------|--------------|-----|------------
```

Add a short list of decisions that need the user's view, for example "14 rows have no customer ID: drop, keep, or look up?"

## Done when

- The raw file is unchanged and the cleaned file has a new name.
- The script runs from start to finish on the raw file with no manual steps.
- Every row count change is in the log with a reason.
- Totals and counts reconcile to the raw file, or the difference is explained.
- The user has approved every drop, merge and fill.
