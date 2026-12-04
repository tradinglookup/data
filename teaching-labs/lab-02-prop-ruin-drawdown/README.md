# Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (44.4M-Path Monte Carlo Dataset)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb)

- **Discipline:** Stochastic Simulation / Quantitative Risk Management / Derivatives and Market Structure
- **Recommended Level:** Advanced Undergraduate or Master's (MSc Quantitative Finance, Financial Engineering, Actuarial Science, Risk Management)
- **Estimated Class Time:** 90 to 120 minutes (or 1-week graded computational problem set)
- **Canonical Reference Pages:** [TradingLookup Pass Probability Study](https://tradinglookup.com/prop-firms/pass-probability-study/) | [TradingLookup Open Data Hub](https://tradinglookup.com/data/) | [Academic Citations](https://tradinglookup.com/academic-citations/)
- **Verified Zenodo DOIs:** [`10.5281/zenodo.24400039`](https://doi.org/10.5281/zenodo.24400039) (`state-of-prop-firms`) | [`10.5281/zenodo.24400015`](https://doi.org/10.5281/zenodo.24400015) (`prop-firms-pass-and-payout-rates`) | [`10.5281/zenodo.24400002`](https://doi.org/10.5281/zenodo.24400002) (`prop-firms-cost-per-payout`)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))

## Module Summary

Retail proprietary trading ("prop firm") evaluation challenges charge an upfront fee for simulated capital subject to profit targets, consistency caps, activation fees, and path-dependent drawdown limits. This lab uses TradingLookup's 44,400,000-path Monte Carlo dataset (`data/monte-carlo-pass-rates.csv`, covering 148 firm plans across 4 markets simulated over 3 trader profiles x 100,000 paths each) together with a built-in pure-Python Monte Carlo simulator to teach stopping-time ruin math, trailing drawdown asymmetry, and expected-cost decomposition.

## Measured Headline Results (Verified From Bundled CSV)

- **Dataset Coverage (`data/monte-carlo-pass-rates.csv`):** 148 unique proprietary trading firm plans (73 forex, 47 futures, 23 crypto, 5 stocks), representing 44,400,000 simulated paths (seed `20261130`, rules as of 2026-11-25). Rule completeness: 52 `measured` full-rule plans and 96 `partial_modeled` plans.
- **Headline Fee vs. Expected Cost to First Payout (Balanced 50% WR / 1.3R profile):** Median headline fee is $300.12 (mean $400.32, range $5.00 to $5,000.00), whereas median expected total cost to first payout is $607.68 (mean $750.69, range $51.76 to $10,551.79), yielding a median cost multiplier of 1.83x (mean 5.84x, max 150.62x on Fundedbit Fast Track 100K).
- **Drawdown Architecture Penalty:**
  - `static` (n = 75): median first-payout probability 85.08% (mean 79.42%), median cost multiplier 1.22x.
  - `eod_trailing` (n = 64): median first-payout probability 37.60% (mean 46.63%), median cost multiplier 2.68x.
  - `intraday_trailing` (n = 9): median first-payout probability 31.15% (mean 34.94%), median cost multiplier 3.19x.
  - Welch two-sample test (`static` vs. all `trailing`, n = 73): +34.23 percentage points (`t = 12.97`, `df = 142.1`).
- **Hidden Activation Fees:** 22 of 148 plans (14.9%) levy post-pass activation fees (median $148.50); their median cost multiplier is 4.75x versus 1.49x for zero-activation plans. Spearman rank correlation between headline fee and cost multiplier is -0.5533.
- **Over-Betting Variance Paradox:** On 5 tight-drawdown plans (including Trade The Pool, Topstep, SizeProp, Sure Leverage Funding, and TradeDay), increasing risk per trade from 0.50% (`conservative_45`, +0.125R EV) to 1.00% (`aggressive_55`, +0.210R EV) *reduces* first-payout probability despite higher per-trade expectancy.
- **Controlled 5,000-Path Simulator (8% target / 5% max DD, Balanced profile, seed 20261130):** Pass rates drop from 81.62% (`static`) to 61.40% (`eod_trailing`, -20.22 pp) and 56.88% (`intraday_trailing`, -24.74 pp).

## Included Files

| File | Purpose |
|---|---|
| `lab_02_prop_ruin_drawdown.ipynb` | Executable Python notebook with empirical analysis + pure-Python Monte Carlo drawdown simulator |
| `lab_02_prop_ruin_drawdown.Rmd` | Base-R Markdown script with empirical tables, Welch test, and R Monte Carlo simulator |
| `problem-set.md` | Five-part 100-point graded quantitative problem set |
| `instructor-solution-key.md` | Complete worked answers, exact outputs, and grading rubric |
| `data/monte-carlo-pass-rates.csv` | 148-plan Monte Carlo summary table (38 columns, CC BY 4.0) |
| `data/LICENSE-CC-BY-4.0.txt` | CC BY 4.0 license and methodology disclosure |
| `CITATION.cff` and `citations/` | CFF, BibTeX, RIS, and APA citation records |

## How to Run

- **Google Colab (1-click):** Click the badge above (synced to the public [`tradinglookup/data`](https://github.com/tradinglookup/data) mirror on release). Cell 1 loads local CSVs if present or fetches the exact snapshot from `tradinglookup/data`.
- **Local Python:** Run inside this folder with standard Python 3 (no third-party packages required).
- **RStudio / Posit Cloud:** Open `lab_02_prop_ruin_drawdown.Rmd` and knit to HTML using base R.
