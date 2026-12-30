---
name: trend-and-seasonality-check
description: "Tells a real trend apart from seasonality, calendar effects, incomplete periods, late-arriving data, base effects and noise in time series such as daily sales, weekly sign-ups or monthly traffic, using year-over-year and like-for-like comparisons, rolling averages and STL seasonal decomposition. Use when someone asks \"is this metric really going down\", \"why does this month look worse\", how to compare month over month or year over year, or how to remove seasonality from data or a chart."
license: MIT
---

# Is It a Real Trend? Check Seasonality in Time Series Data

"Sales dropped 12% this month" is often not a drop at all. The month had fewer weekends, a holiday moved, the data for the last three days has not landed yet, or last month had a one-off spike. This skill checks the usual calendar and data effects before anyone reads a trend into a time series.

## Get the series right first

- **Pick the grain.** Daily data shows weekly cycles and noise; monthly data hides them. Look at both before choosing.
- **Check completeness.** Is the latest period finished? A month to date compared with a full month always looks like a fall. Compare the same number of days, or wait.
- **Check data lag.** Many sources fill in records late (refunds, offline sales, ad conversions). Ask the data owner how long data takes to settle, and grey out or exclude unsettled periods.
- **Check the time zone** that defines a day. Shifting it moves activity across day and month boundaries.
- **Mark known events** on the chart: launches, price changes, campaigns, outages, tracking changes.

## Calendar effects to rule out

- **Day of week.** Many businesses have strong weekly cycles. A month with five Saturdays can look better than one with four.
- **Month length.** February is shorter. Compare daily averages, or per working day, rather than raw monthly totals.
- **Moving holidays.** Holidays tied to lunar or religious calendars fall on different dates each year, so the same month can contain the holiday one year and miss it the next. Check the actual dates for the user's country and years in an official calendar.
- **Fixed holidays and paydays.** Spending often clusters around paydays, which differ by country and employer.
- **School terms, weather and sports events,** where they matter for the business.

## Compare like with like

| Comparison | Good for | Watch out for |
|---|---|---|
| Period over previous period | Fast changes | Seasonality dominates |
| Same period last year | Removing yearly season | Moving holidays, growth in between, different weekday mix |
| Same weekdays last year (364 days back) | Daily data with weekly cycles | Still misses moving holidays |
| Rolling 7 or 28 days | Smoothing weekly cycles | Lags behind turns |
| Against a forecast or target | Judging performance | The forecast's own assumptions |

## Percent change traps

- **Base effects.** A 50% rise after a terrible month may only be a return to normal. Show the level, not only the change.
- **Small numbers.** Going from 4 to 8 is +100% and probably means nothing. Show counts alongside percents.
- **Asymmetry.** Down 50% then up 50% does not get you back where you started (100 to 50 to 75).
- **Averaging growth rates.** For growth over several periods, use the compound rate, not the plain average of each period's rate.

## Smooth and decompose

Smoothing helps the eye but changes the picture:

- A trailing average lags: a turn shows up later than it happened.
- A centered average lines up with the data but cannot be computed for the latest points.
- A window that matches the cycle (7 days for weekly) removes that cycle cleanly.

To split a series into trend, season and leftover, a seasonal decomposition is a good start:

```python
import pandas as pd
from statsmodels.tsa.seasonal import STL

daily = df.set_index("date")["orders"].asfreq("D")
missing_days = int(daily.isna().sum())
daily = daily.interpolate(limit=2, limit_area="inside")
still_missing = int(daily.isna().sum())
if still_missing:
    raise ValueError(f"{still_missing} days still missing after filling short gaps; find out why first")

result = STL(daily, period=7, robust=True).fit()
parts = pd.DataFrame({
    "observed": daily,
    "trend": result.trend,
    "seasonal": result.seasonal,
    "remainder": result.resid,
})
print(f"filled {missing_days} missing days before decomposition")
```

`period=7` assumes a weekly cycle in daily data. For a yearly cycle in monthly data use 12. Do not feed gaps to the decomposition: some versions do not raise an error and instead return trend and remainder columns full of missing values. `limit=2` fills at most two days in a row, so a longer gap is only partly filled; the check stops the script rather than decomposing a half-filled series. Find out why the longer gap exists before going further. Zero-order days are not gaps: if the source leaves out days with no orders, fill those with 0 (after the data owner confirms), not by interpolation. Report how many gaps were filled. Large values in the remainder are the days worth explaining.

## Is the change bigger than normal noise?

- Look at how much the metric usually moves from period to period. A change inside the normal range is not news.
- Plot several past years on the same axes to see whether this year's dip happened before.
- After a spike, expect some fall back toward the usual level. That is not a decline.
- If a formal check is needed, a simple control chart (mean and spread of a stable reference period) or a model with seasonal terms beats eyeballing.

## Report it

```text
Metric:         <name>, <grain>, <time zone>
Latest period:  complete? settled? <yes/no, how handled>
Change:         <level then> to <level now>, <absolute and percent>
Compared with:  <which comparison and why>
Calendar notes: <weekday mix, holidays, month length>
Within normal range? <yes/no, against what>
Likely reading: real change | seasonal | calendar | data lag | too early to tell
```

If the user wants a forecast, say that is a separate job with its own checks on held-out periods, and do not extend a trend line and call it a forecast.
