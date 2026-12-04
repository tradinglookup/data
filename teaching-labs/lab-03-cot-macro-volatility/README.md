# Lab 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-03-cot-macro-volatility/lab_03_cot_macro_volatility.ipynb)

- **Discipline:** Market Microstructure / International Macroeconomics / Derivatives and FX Markets
- **Recommended Level:** Advanced Undergraduate or Master's (MSc Finance, Financial Economics, Monetary Policy, Quantitative Trading)
- **Estimated Class Time:** 90 to 120 minutes (or 1-week graded empirical assignment)
- **Canonical Reference Pages:** [TradingLookup Markets & Crowd Gauge](https://tradinglookup.com/markets/) | [TradingLookup Economic Calendar](https://tradinglookup.com/economic-calendar/) | [TradingLookup Open Data Hub](https://tradinglookup.com/data/)
- **Verified Zenodo DOIs:** [`10.5281/zenodo.24399946`](https://doi.org/10.5281/zenodo.24399946) (`crowd-gauge`) | [`10.5281/zenodo.24399971`](https://doi.org/10.5281/zenodo.24399971) (`economic-calendar`) | [`10.5281/zenodo.24399975`](https://doi.org/10.5281/zenodo.24399975) (`fed-rate-history`)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))

## Module Summary

Small-trader positioning in futures markets reacts directly to central bank policy shifts, yet empirical researchers routinely misalign event studies by ignoring the U.S. Commodity Futures Trading Commission (CFTC) reporting lag (Tuesday cutoff, Friday release). This turnkey lab combines 20 years of weekly CFTC-derived retail positioning (`data/crowd-gauge-history.csv`, 21,308 rows across 22 scopes), 32 years of Federal Funds target-rate actions (`data/fed-rate-history.csv`, 93 rows), and the 2026-2027 global macroeconomic release schedule (`data/economic-calendar.csv`, 222 events across 19 countries) to teach publication-lag event-study design, monetary regime conditioning, and scheduled macro-release clustering.

## Measured Headline Results (Verified From Bundled CSVs)

- **Weekly Positioning Persistence (`data/crowd-gauge-history.csv`, 21,308 rows, 2006-01-06 to 2026-11-27):** Core futures scopes (1,091 weeks each) exhibit strong AR(1) persistence: `euro` 0.9310, `futures` 0.9115, `sp500` 0.9073, `composite` 0.9045, `us-dollar-index` 0.8914, `gold` 0.8691, and `crude-oil` 0.8372. Cross-asset positioning correlates sharply along FX/macro axes: `corr(us-dollar-index, euro) = -0.6290` and `corr(us-dollar-index, gold) = -0.3538`.
- **FOMC Publication-Lag Event Study (`data/fed-rate-history.csv`, 46 rate moves in 2006-2026):** Aligning each Wednesday FOMC move to its first post-decision CFTC Friday release (`+7` to `+13` calendar days) reveals statistically significant positioning volatility spikes in `sp500` (mean weekly `|dV|` rises from 7.69 to 13.07 points, `+5.38`, `t = +2.63`) and `euro` (7.63 to 11.29 points, `+3.66`, `t = +2.02`). Misaligning to the same-week Friday (`+0` to `+6` days, which reflects pre-decision Tuesday positioning) erases both effects (`sp500` `t = +0.37`, `euro` `t = +0.91`).
- **Monetary Regime Conditioning (Fed Funds >= 4.0%, n = 257 weeks vs. <= 1.0%, n = 567 weeks):** Non-reportable US Dollar Index positioning averages 30.56 in high-rate regimes versus 59.28 in low-rate regimes (difference `-28.72` points, `t = -15.52`, `r = -0.3411`), while `crude-oil` falls `-14.14` points (`t = -6.22`) and `sp500` rises `+9.72` points (`t = +4.42`).
- **Macro Release Clustering (`data/economic-calendar.csv`, 222 events, 2026-02-05 to 2027-12-22):** 200 high-impact and 22 medium-impact events (130 central bank rate decisions, 92 macro prints) fall across 143 unique dates, with 48 multi-event collision days (33.6%), peaking at 6 simultaneous central bank decisions on `2027-03-18` (SNB, BoE, BoJ, ECB, SARB, CBRT). Wednesdays (81) and Thursdays (80) account for 72.5% of all events, and 86 of 118 UTC-timestamped events cluster at `12:30 UTC` (50) or `13:30 UTC` (36).

## Included Files

| File | Purpose |
|---|---|
| `lab_03_cot_macro_volatility.ipynb` | Executable Python notebook (pure Python stdlib + optional Colab `pandas`/`matplotlib`) |
| `lab_03_cot_macro_volatility.Rmd` | Base-R Markdown script requiring zero external packages |
| `problem-set.md` | Five-part 100-point graded microstructure and macroeconomics assignment |
| `instructor-solution-key.md` | Complete worked answers, exact empirical values, and grading rubric |
| `data/crowd-gauge-history.csv` | 21,308 weekly CFTC-derived positioning index observations (2006-2026) |
| `data/fed-rate-history.csv` | 93 Federal Funds target-rate records (1994-2026) |
| `data/economic-calendar.csv` | 222 scheduled global central bank and macro releases (2026-2027) |
| `data/LICENSE-CC-BY-4.0.txt` | CC BY 4.0 license and upstream public-domain attribution notice |
| `CITATION.cff` and `citations/` | CFF, BibTeX, RIS, and APA citation records |

## How to Run

- **Google Colab (1-click):** Click the badge above (synced to the public [`tradinglookup/data`](https://github.com/tradinglookup/data) mirror on release). Cell 1 loads local CSVs if present or fetches the exact snapshots from `tradinglookup/data`.
- **Local Python:** Run inside this folder with standard Python 3 (no third-party packages required).
- **RStudio / Posit Cloud:** Open `lab_03_cot_macro_volatility.Rmd` and knit to HTML using base R.
