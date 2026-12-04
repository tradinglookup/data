# Instructor Solution Key 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility

**Reference Code:** `lab_03_cot_macro_volatility.ipynb` and `lab_03_cot_macro_volatility.Rmd`  
**Verified Snapshots:** `data/crowd-gauge-history.csv` (21,308 rows), `data/fed-rate-history.csv` (93 rows), `data/economic-calendar.csv` (222 rows)  
**Archival DOIs:** `10.5281/zenodo.24399946`, `10.5281/zenodo.24399971`, `10.5281/zenodo.24399975`

All numerical answers below are computed directly from the bundled CSV snapshots.

---

## Problem 1 Solution (20 points)

### 1.1 Dataset Scope
- **Total rows:** 21,308 weekly observations
- **Unique scopes:** 22 (19 individual markets plus `futures`, `crypto`, and `composite`)
- **Date span:** `2006-01-06` through `2026-11-27`

### 1.2 Core Scope Summary and Persistence

| Scope | `n` | Mean | Std. Dev. | AR(1) | Mean `|dV|` |
|---|---:|---:|---:|---:|---:|
| `composite` | 1,091 | 50.23 | 15.63 | 0.9045 | 5.04 |
| `futures` | 1,091 | 52.35 | 14.73 | 0.9115 | 4.70 |
| `sp500` | 1,091 | 50.05 | 29.65 | 0.9073 | 7.92 |
| `gold` | 1,091 | 53.81 | 32.27 | 0.8691 | 10.92 |
| `us-dollar-index` | 1,091 | 49.39 | 31.31 | 0.8914 | 10.26 |
| `euro` | 1,091 | 52.70 | 30.33 | 0.9310 | 7.78 |
| `crude-oil` | 1,091 | 55.70 | 31.11 | 0.8372 | 12.21 |
| `bitcoin` | 400 | 44.61 | 29.10 | 0.8945 | 9.29 |

### 1.3 Cross-Asset Positioning Correlations (`n = 1,091` Common Weeks)
- `corr(us-dollar-index, euro) = -0.6290`
- `corr(us-dollar-index, gold) = -0.3538`
- `corr(euro, yen) = +0.3389`
- `corr(sp500, nasdaq-100) = +0.2701`
- `corr(gold, crude-oil) = +0.1585`
- `corr(sp500, us-dollar-index) = +0.0417`

**Economic interpretation:** Because the ICE US Dollar Index (DXY) carries a 57.6% weight on the euro, retail positioning in DXY futures moves directly opposite EUR/USD futures (`r = -0.6290`). Similarly, gold is priced in US dollars and serves as a dollar-debasement hedge, generating a robust negative positioning co-movement (`r = -0.3538`).

**Grading Rubric (20 pts):** 4 pts counts/span, 8 pts core scope table, 8 pts correlation pairs and economic interpretation.

---

## Problem 2 Solution (25 points)

### 2.1 Federal Funds Rate Moves
- **Full 1994-2026 sample (`n = 93` rows, 92 moves):** 52 hikes, 40 cuts (0 holds recorded as changes). Largest single hike: `+75 bp`; largest single cut: `-100 bp`.
- **Overlapping 2006-2026 Crowd Gauge window (`date >= 2006-01-06`):** 46 rate moves (25 hikes, 21 cuts), mapping 1-to-1 to 46 unique Window A Friday releases and 46 unique Window B Friday releases.

### 2.2 FOMC Event-Window Volatility (`mean |dV|`)

| Scope | Window A (`+0..6d`, `n = 46`) | Non-Event A | Diff A | Welch `t` (A) | Window B (`+7..13d`, `n = 46`) | Non-Event B | Diff B | Welch `t` (B) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `sp500` | 8.64 | 7.89 | +0.76 | +0.37 | 13.07 | 7.69 | +5.38 | **+2.63** |
| `euro` | 9.07 | 7.72 | +1.35 | +0.91 | 11.29 | 7.63 | +3.66 | **+2.02** |
| `us-dollar-index` | 11.07 | 10.23 | +0.84 | +0.52 | 11.69 | 10.20 | +1.49 | +0.91 |
| `gold` | 14.87 | 10.74 | +4.13 | +1.48 | 12.44 | 10.85 | +1.60 | +0.69 |
| `futures` | 5.49 | 4.66 | +0.83 | +1.09 | 5.48 | 4.66 | +0.81 | +1.34 |
| `crude-oil` | 11.83 | 12.22 | -0.39 | -0.23 | 12.53 | 12.19 | +0.34 | +0.16 |

### 2.3 Reporting-Lag Lesson
Scheduled FOMC rate announcements occur on Wednesdays at 14:00 ET, whereas the CFTC COT report released two days later (Friday) freezes open interest as of **Tuesday** market close (the day *before* the FOMC announcement). Consequently, Window A (`+0..6` days) mostly captures pre-announcement positioning and produces noisy null tests (`sp500` `t = +0.37`, `euro` `t = +0.91`). Only Window B (`+7..13` days) measures the Tuesday snapshot *following* the Wednesday policy shock, where `sp500` weekly positioning turnover jumps by +70% (7.69 to 13.07 points, `t = +2.63`) and `euro` turnover rises by +48% (7.63 to 11.29 points, `t = +2.02`). This demonstrates why event-study alignment must track the **measurement cutoff date**, not merely the **publication date**.

**Grading Rubric (25 pts):** 5 pts Fed move counts, 12 pts exact Window A vs. Window B table, 8 pts reporting-lag explanation.

---

## Problem 3 Solution (20 points)

### 3.1 and 3.2 High-Rate (`>= 4.0%`, `n = 257` weeks) vs. Low-Rate (`<= 1.0%`, `n = 567` weeks) Regimes

| Scope | Pearson `r` (Rate vs. Index) | High-Rate Mean (`n = 257`) | Low-Rate Mean (`n = 567`) | Diff (High - Low) | Welch `t` |
|---|---:|---:|---:|---:|---:|
| `us-dollar-index` | -0.3411 | 30.56 | 59.28 | -28.72 | -15.52 |
| `crude-oil` | -0.1789 | 45.97 | 60.11 | -14.14 | -6.22 |
| `futures` | +0.2573 | 58.38 | 49.00 | +9.38 | +9.72 |
| `sp500` | +0.1454 | 56.33 | 46.61 | +9.72 | +4.42 |
| `euro` | +0.1002 | 58.13 | 48.20 | +9.93 | +4.75 |
| `gold` | +0.0332 | 51.87 | 51.30 | +0.57 | +0.25 |

### 3.3 Economic Interpretation
Small-trader DXY positioning is sharply **contrarian** to US interest-rate cycles: during high-rate regimes (2006-2007 and 2022-2026) when wide US yield differentials attract institutional long-dollar carry flows, non-reportable traders lean heavily short the dollar (mean index 30.56 vs. 59.28 in zero-rate eras, `t = -15.52`) and long the euro (`+9.93`, `t = +4.75`). In contrast, `gold` shows essentially zero sensitivity to the nominal Fed Funds level (`r = +0.0332`, `t = +0.25`), consistent with gold reacting primarily to real-rate shocks and inflation surprises rather than nominal policy levels alone.

**Grading Rubric (20 pts):** 12 pts exact regime table and correlations, 8 pts contrarian vs. institutional carry-flow interpretation.

---

## Problem 4 Solution (20 points)

### 4.1 Calendar Composition (`data/economic-calendar.csv`)
- **Total events:** 222 across 19 countries and 28 distinct `event_slug` types (`2026-02-05` to `2027-12-22`)
- **Impact split:** 200 `high`-impact, 22 `medium`-impact
- **Category split:** 130 central bank rate decisions, 92 macroeconomic data releases

### 4.2 Multi-Event Collision Dates
- **Unique dates:** 143
- **Multi-event collision dates (`>= 2` events):** 48 dates (33.6% of all active calendar dates)
- **Top 5 busiest collision dates:**
  1. `2027-03-18`: **6 events** (`snb`, `boe`, `boj`, `ecb`, `sarb`, `tcmb` — six central bank rate decisions on one Thursday)
  2. `2027-04-28`: **5 events** (`boc`, `boj`, `bot`, `copom`, `fomc` — five central bank decisions including the Federal Reserve and Bank of Japan)
  3. `2026-12-09`: **4 events** (`boc`, `cbk`, `copom`, `fomc`)
  4. `2027-04-29`: **4 events** (paired back-to-back with the 5-event `2027-04-28` cluster)
  5. `2027-10-27`: **4 events**

### 4.3 Day-of-Week and UTC Release Clock
- **Day-of-week distribution:** Wednesday 81, Thursday 80, Friday 41, Tuesday 14, Monday 6. Wednesdays and Thursdays alone represent 161 of 222 events (**72.5%**).
- **Exact UTC timestamps:** 118 of 222 events carry exact UTC times; the remaining 104 are date-only central bank announcements without a fixed publication minute.
- **Top 6 UTC windows:** `12:30 UTC` (50 events), `13:30 UTC` (36 events), `19:00 UTC` (8 events), `13:45 UTC` (6 events), `07:00 UTC` (5 events), `14:45 UTC` (4 events).
- **Why `12:30 UTC` and `13:30 UTC` dominate:** Major US macroeconomic releases (Nonfarm Payrolls, CPI, PPI, Retail Sales, PCE, GDP) publish at **08:30 AM Eastern Time**, which maps to `12:30 UTC` during US Daylight Saving Time (March-November) and `13:30 UTC` during Eastern Standard Time (November-March). Together they account for 86 of 118 (72.9%) timestamped events.

**Grading Rubric (20 pts):** 6 pts calendar totals, 7 pts collision dates and `2027-03-18` list, 7 pts day-of-week and UTC DST/EST explanation.

---

## Problem 5 Solution (15 points)

A complete 150-to-250-word institutional risk note should synthesize all three empirical channels:
1. **Delayed positioning turnover:** Desks monitoring CFTC small-trader flows as a crowding signal must lag FOMC event filters to the post-decision Tuesday cutoff (`+7` to `+13` day Friday release), where `sp500` positioning swings jump +5.38 points (`t = +2.63`) and `euro` swings rise +3.66 points (`t = +2.02`).
2. **Macro-regime conditioning:** Static crowding thresholds misclassify positioning across interest-rate cycles because high-rate regimes (`Fed Funds >= 4.0%`) shift baseline small-trader `us-dollar-index` positioning down by -28.72 points (`t = -15.52`) and `crude-oil` down by -14.14 points (`t = -6.22`).
3. **Synchronized liquidity gaps:** Because 72.5% of major global releases land on Wednesdays and Thursdays, 33.6% of active calendar dates involve multi-event collisions (such as six central banks on `2027-03-18` and five on `2027-04-28`), and 72.9% of timestamped releases hit at `12:30`/`13:30 UTC`, risk limits and intraday stop buffers should scale down ahead of mid-week policy clusters rather than treating releases as independent shocks.

**Grading Rubric (15 pts):** 5 pts per channel with accurate citation of empirical statistics and practical risk-management synthesis.
