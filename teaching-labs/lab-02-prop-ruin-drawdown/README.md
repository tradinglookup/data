# Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (Monte Carlo Dataset, Version 1.2.1)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb)

- **Discipline:** Stochastic Simulation / Quantitative Risk Management / Derivatives and Market Structure
- **Recommended Level:** Advanced Undergraduate or Master's (MSc Quantitative Finance, Financial Engineering, Actuarial Science, Risk Management)
- **Estimated Class Time:** 90 to 120 minutes (or 1-week graded computational problem set)
- **Canonical Reference Pages:** [TradingLookup Pass Probability Study](https://tradinglookup.com/prop-firms/pass-probability-study/) | [TradingLookup Open Data Hub](https://tradinglookup.com/data/) | [Academic Citations](https://tradinglookup.com/academic-citations/)
- **Study, all versions:** [`10.5281/zenodo.24827828`](https://doi.org/10.5281/zenodo.24827828)
- **Related records:** [`10.5281/zenodo.24400039`](https://doi.org/10.5281/zenodo.24400039) (`state-of-prop-firms`) | [`10.5281/zenodo.24400015`](https://doi.org/10.5281/zenodo.24400015) (`prop-firms-pass-and-payout-rates`) | [`10.5281/zenodo.24400002`](https://doi.org/10.5281/zenodo.24400002) (`prop-firms-cost-per-payout`)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))

## Module Summary

Retail proprietary trading ("prop firm") evaluation challenges charge an upfront fee for simulated capital subject to profit targets, consistency caps, activation fees, and path-dependent drawdown limits. This lab uses TradingLookup's Monte Carlo dataset (`data/monte-carlo-pass-rates.csv`, 154 firm plans across 4 markets, 4 trader profiles, 100,000 paths each: 61,600,000 paths) and a pure-Python simulator to teach stopping-time ruin math, trailing drawdowns and expected-cost decomposition.

**Corrected December 2026.** Version 1.1.0 of the dataset used wrong loss limits and rules for some firms. Do not reuse its figures. This lab uses version 1.2.1.

## Headline Results (Simulated, From the Bundled CSV)

Every pass rate, payout probability and expected cost here comes from a computer model, not from real traders. The baseline (Balanced) trader wins on average, so these are not odds for a typical buyer.

- **Coverage:** 154 plans (76 forex, 48 futures, 25 crypto, 5 stocks), seed `20261130`, rules as of 2026-12-22. For 80 plans (`measured`) the firm states the profit targets, loss limits and payout minimum. The other 74 (`partial_modeled`) have at least one input assumed or converted, named in `modeled_fields`.
- **Fee and expected cost (Balanced profile):** the median headline fee is $349.00 and the median expected cost to a first payout is $609.92 (mean $808.40, range $82.34 to $10,517.82). The median cost multiplier is 1.96x (mean 4.73x, maximum 179.93x).
- **Drawdown types, median first-payout probability and median cost multiplier:**
  - `static` (n = 79): 82.04%, 1.22x.
  - `balance_trailing` (n = 14), which follows the closed balance after each trade: 50.45%, 2.02x.
  - `eod_trailing` (n = 47): 35.87%, 2.66x.
  - `intraday_trailing` (n = 14): 33.23%, 3.31x.
  - Welch test, `static` against all trailing (n = 75): +37.25 percentage points (`t = 15.51`, `df = 151.4`). The groups also differ in market, fee and target, so this is an association.
- **Activation fees:** 16 of 154 plans (10.4%) state an activation fee (median $134.50). Their median cost multiplier is 4.43x, against 1.54x for the rest. For 64 of the rest, no activation fee was stated and the model counts $0.
- **Bet size:** on one plan (Vanquish Trader), the higher-expectancy profile that risks 1.00% per trade reaches a payout less often than the one that risks 0.50%.
- **Controlled 5,000-path simulator (8% target, 5% maximum drawdown, Balanced profile):** 81.62% pass under `static`, 61.40% under `eod_trailing`, 56.88% under `balance_trailing` and 55.82% under `intraday_trailing`.

## Included Files

| File | Purpose |
|---|---|
| `lab_02_prop_ruin_drawdown.ipynb` | Executable Python notebook with empirical analysis + pure-Python Monte Carlo drawdown simulator |
| `lab_02_prop_ruin_drawdown.Rmd` | Base-R Markdown script with empirical tables, Welch test, and R Monte Carlo simulator |
| `problem-set.md` | Five-part 100-point graded quantitative problem set |
| `instructor-solution-key.md` | Complete worked answers, exact outputs, and grading rubric |
| `data/monte-carlo-pass-rates.csv` | 154-plan Monte Carlo summary table (47 columns, CC BY 4.0) |
| `data/LICENSE-CC-BY-4.0.txt` | CC BY 4.0 license and methodology disclosure |
| `CITATION.cff` and `citations/` | CFF, BibTeX, RIS, and APA citation records |

## How to Run

- **Google Colab (1-click):** Click the badge above (synced to the public [`tradinglookup/data`](https://github.com/tradinglookup/data) mirror on release). Cell 1 loads local CSVs if present or fetches the exact snapshot from `tradinglookup/data`.
- **Local Python:** Run inside this folder with standard Python 3 (no third-party packages required).
- **RStudio / Posit Cloud:** Open `lab_02_prop_ruin_drawdown.Rmd` and knit to HTML using base R.
