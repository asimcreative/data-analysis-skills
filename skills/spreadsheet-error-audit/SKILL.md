---
name: spreadsheet-error-audit
description: "Audits an Excel or Google Sheets workbook or financial model for errors that quietly break totals: hardcoded numbers in formulas, typed-over formulas, SUM ranges that miss new rows, inconsistent formulas, approximate VLOOKUP matches, numbers stored as text, hidden rows and sheets, IFERROR masking and broken links, with a findings log by cell and impact. Use when someone shares a spreadsheet to check, asks \"why is my Excel total wrong\", wants a budget or financial model reviewed, or before a workbook is used for a decision."
license: MIT
---

# Audit an Excel Spreadsheet or Financial Model for Errors

Spreadsheets fail silently. A total that skips the last ten rows, a price typed over a formula, or a lookup that matches the wrong row gives a plausible number that nobody questions. This skill audits a workbook in a set order and writes every finding with its cell reference and how much it moves the result.

## Rules for the audit

- **Work on a copy.** Never edit the user's original file. Name the copy clearly as an audit copy.
- **Change nothing that matters without asking.** Report findings and proposed fixes; let the user approve each fix.
- **Note the version.** Record the file name, date and who supplied it, so findings point to the right version.
- **Ask what it is for.** Which outputs matter, and who relies on them? That sets where to look hardest.

## Map the workbook first

Before checking cells, sketch how the file works:

- List every sheet, including hidden and very hidden ones, and what each does: inputs, calculations, outputs, lookups, scratch.
- Find hidden rows and columns, grouped sections, and cells with white text or tiny fonts.
- List named ranges and check what each points to. Names pointing to `#REF!` or to the wrong sheet are common after edits.
- List external links to other files. Find out whether those files still exist and are current.
- Check whether calculation is set to manual. If so, the numbers on screen may be stale.
- Note any macros or scripts, and do not run them without the user's OK.

## Checks, in order of how often they bite

1. **Hardcoded numbers in formulas.** `=B4*1.17` hides an assumption. Every constant should live in a labelled input cell. List each one found.
2. **Typed-over formulas.** A row of formulas with one plain number in the middle. Use the formulas view or a "show formulas" mode to spot them.
3. **Inconsistent formulas.** A formula that differs from its neighbours down a column or across a row. Check that copied formulas refer to the right relative and absolute cells.
4. **Ranges that miss data.** `=SUM(B2:B99)` when data now runs to row 140. Check every total's range against where the data actually ends.
5. **Lookups.** In the classic VLOOKUP, leaving out the last argument means approximate match, which returns a nearby row on unsorted data instead of an error. Check that exact match is set where intended, and that lookup keys have no stray spaces or mismatched types.
6. **Numbers stored as text.** They look like numbers but are skipped by SUM or sorted wrongly. Watch for left-aligned numbers and imported data.
7. **Filters and hidden rows.** SUM counts hidden and filtered-out rows. SUBTOTAL always skips rows hidden by a filter, but skips rows hidden by hand only with the 101 to 111 function codes (`SUBTOTAL(109, ...)` rather than `SUBTOTAL(9, ...)`); AGGREGATE has its own options. Check which behaviour the total needs, and whether a filter is active right now.
8. **Errors masked.** `IFERROR(..., 0)` can turn a real problem into a zero. Find where it is used and test what it hides.
9. **Circular references.** Intended ones need iteration settings and a note; unintended ones need fixing.
10. **Units and signs.** Thousands versus units, percent stored as 5 versus 0.05, costs as positive in one sheet and negative in another.
11. **Dates.** Text dates, two-digit years, and day-month order flipped on import.
12. **Merged cells** that break sorting, filtering and formulas copied across them.

## Recompute what matters

For each key output:

- Recompute it a second way: a pivot table, a separate simple formula, or a short script on an exported copy.
- Check that totals equal the sum of their parts across sheets.
- Test a change: raise one input and see that outputs move in the expected direction and size.
- Try extreme or empty inputs and see whether formulas break.

## The findings log

```text
# | Sheet!Cell | Finding | Impact on key output | Severity | Proposed fix | Approved?
1 | Summary!F12 | SUM range stops at row 99; data ends at row 140 | Total understated by 18,400 | High | Extend range or use a table reference | 
2 | Calc!D5:D60 | Tax rate typed as 1.17 inside formulas | Hidden assumption; wrong if rate changes | Medium | Move to labelled input cell | 
```

Values in the example are hypothetical. Severity: **High** changes a key output or decision, **Medium** is a risk on future edits, **Low** is tidiness.

## Hand back

- A short summary: how many findings by severity, and how much the key outputs move if the high ones are fixed.
- The findings log.
- Suggestions to make the file safer: inputs on one sheet with labels, structured tables instead of fixed ranges, check cells that flag when totals disagree, a version note.

Apply fixes only to the audit copy and only after the user approves them, then show the before and after values for each key output.
