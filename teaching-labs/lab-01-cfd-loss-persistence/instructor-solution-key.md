# Instructor Solution Key 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures

**Reference Code:** `lab_01_cfd_loss_persistence.ipynb` and `lab_01_cfd_loss_persistence.Rmd`  
**Verified Snapshot:** `data/cfd-loss-rates-live.csv` (31 rows) and `data/cfd-loss-rates-history.csv` (404 rows)  
**Archival DOI:** `10.5281/zenodo.23735499`

All numerical answers below are computed directly from the bundled CSV snapshots. Accept minor rounding differences at the second decimal place (e.g., quantile interpolation methods between Python `statistics.quantiles` and R `quantile(..., type=7)`).

---

## Problem 1 Solution (20 points)

### 1.1 Cross-Sectional Summary (`n = 31` live brokers)
- **Mean:** 70.40% (exact: 70.3997%)
- **Median:** 73.46%
- **Sample standard deviation:** 7.27 pp (exact: 7.2719 pp)
- **Quartiles (Python inclusive/exclusive and R Type 7):** Q1 = 65.00%, Q3 = 75.00%, IQR = 10.00 pp
- **Minimum:** 51.00% (`eToro`)
- **Maximum:** 84.00% (`Libertex`)

### 1.2 Concentration Thresholds
- **Brokers >= 65%:** 27 of 31 (87.1%)
- **Brokers >= 70%:** 17 of 31 (54.8%)

### 1.3 Audit of Unconfirmed Entities
- The two brokers labeled `Regulator: Not confirmed` in `notes` are **eToro** (`51%`, footer lists both eToro (UK) Ltd and eToro (Europe) Ltd) and **AvaTrade** (`65%`, site lists 6 group entities).
- Treating eToro's 51% figure as a clean UK FCA benchmark is misleading because (a) the legal entity behind the disclosed figure is unconfirmed, (b) multi-asset copy-trading platforms mix different product structures and client cohorts relative to single-line UK CFD brokers, and (c) excluding unconfirmed entities raises the FCA-only minimum from 51.00% to 55.00% (`Darwinex`).

**Grading Rubric (20 pts):** 10 pts exact summary statistics, 4 pts threshold counts, 6 pts entity audit and methodological explanation.

---

## Problem 2 Solution (20 points)

### 2.1 Breakdown by Regulator

| Regulator | Count (`n`) | Mean (%) | Median (%) | Std. Dev. (pp) | Min (%) | Max (%) |
|---|---:|---:|---:|---:|---:|---:|
| FCA | 22 | 70.41 | 71.80 | 6.05 | 55.00 | 78.23 |
| CySEC | 6 | 73.91 | 73.78 | 8.06 | 65.00 | 84.00 |
| BaFin | 1 | 74.00 | 74.00 | n/a | 74.00 | 74.00 |
| Not confirmed | 2 | 58.00 | 58.00 | 9.90 | 51.00 | 65.00 |
| **EU combined (CySEC + BaFin)** | **7** | **73.92** | **74.00** | **7.36** | **65.00** | **84.00** |

### 2.2 Welch Two-Sample t-Test (EU vs. FCA)
- **Mean difference (EU - FCA):** +3.52 pp (73.92% - 70.41%)
- **Welch standard error:** 3.07 pp
- **t-statistic:** `t = 1.147`
- **Welch degrees of freedom:** `df = 8.75`
- **Decision at 5% (two-sided critical value `t_{0.975, 8.75} = 2.27`):** Fail to reject the null hypothesis of equal means (`p > 0.28`).

### 2.3 Economic Interpretation
Although EU-regulated entities in this UK-viewed sample average 3.52 pp higher than FCA entities, the difference is statistically indistinguishable from zero given small sample size (`n = 7`) and high dispersion. Both jurisdictions enforce substantially similar leverage caps and risk warnings, and retail account losses exceed 70% at the median under both regimes.

**Grading Rubric (20 pts):** 8 pts regulator table, 7 pts Welch t-test calculation, 5 pts statistical and economic interpretation.

---

## Problem 3 Solution (25 points)

### 3.1 and 3.2 Panel Audit
- **Total rows:** 404 observations across 18 unique brokers and 34 calendar quarters (`2018-Q3` through `2026-Q4`).
- **Clean unflagged panel (13 brokers):** 303 broker-quarter observations after excluding `eToro`, `AvaTrade`, `Spreadex`, `Trading 212`, and `FxPro`.

### 3.3 Regression Results (`loss_rate_pct` on `t`, where `2018-Q3 = 0`)

| Model | Sample | `n` | Intercept (%) | Slope (pp/qtr) | Annualized Slope (pp/yr) | SE | t-stat | `R^2` |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Model A (Pooled OLS) | All 18 brokers | 404 | 74.11 | -0.0965 | -0.386 | 0.0289 | -3.34 | 0.0269 |
| Model B (Pooled OLS) | 13 unflagged | 303 | 75.05 | -0.1356 | -0.542 | 0.0310 | -4.38 | 0.0599 |
| Model C (Broker FE) | 13 unflagged | 303 | Broker-specific | -0.2145 | -0.858 | 0.0231 | -9.29 | 0.2298 (within) |

### 3.4 Annual Trajectory (13 Unflagged Brokers)
- 2018 (`n = 12`): median 78.79%, mean 77.03%
- 2019 (`n = 26`): median 74.50%, mean 74.78%
- 2020 (`n = 33`): median 74.00%, mean 74.07%
- 2021 (`n = 38`): median 73.00%, mean 72.10%
- 2022 (`n = 41`): median 73.00%, mean 72.57%
- 2023 (`n = 40`): median 73.00%, mean 73.53%
- 2024 (`n = 40`): median 71.00%, mean 71.29%
- 2025 (`n = 40`): median 71.16%, mean 71.26%
- 2026 (`n = 33`): median 70.53%, mean 71.36%

### 3.5 Why Broker Fixed Effects Steepen the Estimated Slope
The panel is unbalanced: several higher-loss brokers enter the Wayback archive only in later years (for example, `Swissquote` enters in `2025-Q2` at 82.48%, `Plus500` in `2022-Q1` at 73.0%, and `Markets.com` in `2020-Q2` at 74.93% before rising to 81.90%). In pooled OLS (Model B), late entry of high-loss brokers creates positive compositional correlation with `t`, attenuating the downward slope from -0.2145 pp/quarter to -0.1356 pp/quarter. Removing time-invariant broker levels in Model C recovers the steeper within-broker decline (-0.858 pp/year) and cuts the standard error from 0.0310 to 0.0231.

**Grading Rubric (25 pts):** 5 pts panel counts and hygiene filter, 12 pts exact estimates across Models A-C, 8 pts unbalanced-panel compositional bias explanation.

---

## Problem 4 Solution (20 points)

### 4.1 Consecutive-Quarter AR(1) (13 Unflagged Brokers)
- **Consecutive broker-quarter pairs:** `n = 273`
- **Intercept (`alpha`):** 8.61
- **AR(1) persistence (`phi`):** 0.8790 (`SE = 0.0298`, `t = 29.54`, `R^2 = 0.7630`)
- **Implied stationary long-run mean (`alpha / (1 - phi)`):** 71.15%

### 4.2 Mathematical Mechanism of Overlapping Windows
Let $L_t = \frac{1}{4}(q_t + q_{t-1} + q_{t-2} + q_{t-3})$ represent a 4-quarter trailing average of i.i.d. quarterly loss shares $q_t$ with variance $\sigma^2$. Because $L_t$ and $L_{t-1}$ share three of four terms ($q_{t-1}, q_{t-2}, q_{t-3}$), $\text{Var}(L_t) = \frac{4}{16}\sigma^2 = \frac{1}{4}\sigma^2$ and $\text{Cov}(L_t, L_{t-1}) = \frac{3}{16}\sigma^2$, yielding $\text{Corr}(L_t, L_{t-1}) = \frac{3/16}{4/16} = \frac{3}{4} = 0.75$ purely from rolling-window overlap. An empirical $\hat{\phi} = 0.8790$ exceeds the 0.75 mechanical overlap floor, confirming genuine structural persistence across brokers and market regimes (and implying that OLS standard errors in Model C would need cluster-robust or Newey-West adjustments in formal publication).

### 4.3 One-Way ANOVA Variance Decomposition
- **All 18 brokers (`n = 404`):** 52.37% between-broker, 47.63% within-broker.
- **13 unflagged brokers (`n = 303`):** 44.63% between-broker, 55.37% within-broker.
- **Interpretation:** Nearly half of all variation in historical loss rates is persistent cross-broker dispersion (reflecting differences in fee schedules, financing spreads, marketing channels, and client trading frequency), while slightly over half is within-broker temporal variation driven by macroeconomic volatility regimes and gradual post-2018 drift.

**Grading Rubric (20 pts):** 7 pts AR(1) estimation and long-run mean, 7 pts mathematical derivation of 0.75 overlap correlation, 6 pts ANOVA decomposition and interpretation.

---

## Problem 5 Solution (15 points)

### 5.1 Broker-Level Earliest Archive vs. 2026 Live Snapshot (13 Unflagged Brokers)
- **Mean broker change:** -4.89 pp
- **Median broker change:** -6.00 pp
- **Largest reductions:** `Tickmill` (-13.00 pp, 81.00% to 68.00%), `FXCM UK` (-12.79 pp, 79.79% to 67.00%), `CMC Markets` (-9.00 pp, 78.00% to 69.00%), `IG` (-9.00 pp, 79.00% to 70.00%).
- **Only two brokers with increases:** `Markets.com` (+6.97 pp, 74.93% to 81.90%) and `Plus500` (+3.00 pp, 73.00% to 76.00%).

### 5.2 Model Policy Evaluation Benchmarks
A strong 150-to-250-word memo should conclude that ESMA/FCA interventions produced a statistically measurable but economically modest reduction in retail CFD loss rates: within-broker disclosures declined by roughly 0.86 pp per year (median broker drop of 6.00 pp since earliest archive, with annual unflagged medians easing from 78.79% in 2018 to 70.53% in 2026). However, eight years after leverage caps and mandatory warnings took effect, the cross-sectional median remains 73.46% across 31 brokers, the AR(1) stationary mean sits at 71.15%, and 27 of 31 brokers still report at least 65% losing accounts. Disclosure mandates improved market transparency and likely curtailed extreme tail-leverage wipeouts, but they did not overturn the negative-expectancy arithmetic of spread costs, overnight financing, and retail overtrading.

**Grading Rubric (15 pts):** 6 pts exact broker-level delta calculations and identifying `Markets.com` and `Plus500`, 9 pts disciplined empirical synthesis grounded in Problems 1-4.
