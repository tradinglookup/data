# Problem Set 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility

**Datasets:** `data/crowd-gauge-history.csv` (21,308 rows), `data/fed-rate-history.csv` (93 rows), and `data/economic-calendar.csv` (222 rows)  
**Starter Templates:** `lab_03_cot_macro_volatility.ipynb` (Python) or `lab_03_cot_macro_volatility.Rmd` (R)  
**Total Points:** 100  
**Canonical Data Documentation:** https://tradinglookup.com/markets/ | https://tradinglookup.com/economic-calendar/ | https://tradinglookup.com/data/

---

## Background

Weekly CFTC Commitments of Traders (COT) reports disclose aggregate long and short futures positions of non-reportable (small) traders, measured as of Tuesday market close and published on Friday afternoon. TradingLookup's Crowd Gauge normalizes these raw positioning levels onto a 0-to-100 rolling percentile scale (`value_0_100`). In this lab you examine positioning persistence, design a publication-lag-aligned FOMC event study across 20 years of Federal Reserve rate moves, test how interest-rate regimes shift cross-asset positioning, and quantify upcoming central bank release clustering.

---

## Problem 1: Positioning Persistence and Cross-Asset Structure (20 points)

Using `data/crowd-gauge-history.csv`:
1. Report the total row count, total number of unique `scope` series, and overall date span.
2. For each of the 8 core scopes (`composite`, `futures`, `sp500`, `gold`, `us-dollar-index`, `euro`, `crude-oil`, `bitcoin`), compute the observation count (`n`), mean, sample standard deviation, first-order autocorrelation `AR(1)`, and mean weekly absolute positioning swing `mean |V_t - V_{t-1}|`.
3. Align the 7 major futures scopes (`sp500`, `nasdaq-100`, `gold`, `crude-oil`, `us-dollar-index`, `euro`, `yen`) on their common dates (verify `n = 1,091` weeks) and report the Pearson correlations for the six pairs: `(us-dollar-index, euro)`, `(us-dollar-index, gold)`, `(euro, yen)`, `(sp500, nasdaq-100)`, `(gold, crude-oil)`, and `(sp500, us-dollar-index)`. Explain the economic sign of the top two negative correlations.

## Problem 2: FOMC Event Study and CFTC Reporting-Lag Alignment (25 points)

Combine `data/fed-rate-history.csv` and `data/crowd-gauge-history.csv`:
1. From `fed-rate-history.csv`, count total rate moves (`change_bp` non-empty) across the full 1994-2026 sample (split into hikes and cuts, noting the largest single hike and cut) and the subset of moves overlapping the Crowd Gauge window (`date >= 2006-01-06`).
2. For each of the 46 overlapping Federal Funds moves, match the move date to two candidate Friday CFTC release dates:
   - **Window A (Naive same-week):** first Friday `0` to `6` calendar days after the move.
   - **Window B (Lag-aligned post-decision):** first Friday `7` to `13` calendar days after the move.
3. For `sp500`, `euro`, `us-dollar-index`, `gold`, `futures`, and `crude-oil`, compute the mean weekly positioning volatility `|dV|` inside each event window versus all non-event weeks, together with a Welch two-sample t-test.
4. Explain why `sp500` and `euro` show statistically significant volatility jumps in Window B (`t = +2.63` and `t = +2.02`) yet null results in Window A (`t = +0.37` and `t = +0.91`). What general empirical pitfall does this illustrate for event studies using delayed regulatory reports?

## Problem 3: Monetary Policy Regime Conditioning (20 points)

Construct the weekly effective Federal Funds midpoint rate `(target_low_pct + target_high_pct) / 2` active on every Friday in `crowd-gauge-history.csv` (1,091 weeks from 2006-01-06 to 2026-11-27).
1. For `us-dollar-index`, `crude-oil`, `futures`, `sp500`, `euro`, and `gold`, compute the full-sample Pearson correlation between the Fed Funds midpoint rate and weekly `value_0_100`.
2. Partition weeks into **High-Rate Regime** (`Fed Funds >= 4.0%`) and **Low-Rate Regime** (`Fed Funds <= 1.0%`). Report the week counts (`n`), group means, differences, and Welch t-statistics for all six scopes.
3. Discuss the striking `-28.72`-point drop in `us-dollar-index` small-trader positioning during high-rate regimes (`t = -15.52`): does this reflect momentum chasing or contrarian fading of US dollar strength during tightening cycles?

## Problem 4: Scheduled Macroeconomic Release Clustering (20 points)

Using `data/economic-calendar.csv`:
1. Report total scheduled events, unique countries, unique `event_slug` types, date range, `high` versus `medium` impact counts, and the split between central bank rate decisions and macroeconomic data releases.
2. Compute the number of unique release dates and the number (and share) of multi-event collision dates (`>= 2` scheduled events on the same calendar day). Identify the top 5 busiest collision dates and list the exact scheduled events on the single busiest day (`2027-03-18`).
3. Report the day-of-week distribution and the top 6 exact UTC release times (`HH:MM` extracted from `datetime_utc`, noting how many of the 222 rows include exact UTC timestamps). Explain why `12:30 UTC` and `13:30 UTC` dominate the intraday release clock.

## Problem 5: Market Microstructure Risk Note (15 points)

In 150 to 250 words, write a concise institutional risk note explaining how a multi-asset desk or systematic strategy should incorporate (a) CFTC publication-lag dynamics from Problem 2, (b) high-rate regime positioning skew from Problem 3, and (c) multi-central-bank collision days such as `2027-03-18` and `2027-04-28` from Problem 4 into event-risk sizing and liquidity budgeting. Cite exact measured figures from your analysis.
