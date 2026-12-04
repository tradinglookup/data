# Problem Set 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures

**Datasets:** `data/cfd-loss-rates-live.csv` (31 rows) and `data/cfd-loss-rates-history.csv` (404 rows)  
**Starter Templates:** `lab_01_cfd_loss_persistence.ipynb` (Python) or `lab_01_cfd_loss_persistence.Rmd` (R)  
**Total Points:** 100  
**Canonical Data Documentation:** https://tradinglookup.com/brokers/cfd-loss-rates/ | https://tradinglookup.com/data/

---

## Background

In August 2018, ESMA introduced retail Contract for Difference (CFD) product intervention rules capping leverage (30:1 major FX down to 2:1 crypto), enforcing negative balance protection, and mandating a standardized risk warning displaying the percentage of retail investor accounts losing money over the trailing 12 months. The UK FCA made equivalent rules permanent under COBS 22.5 in 2019. You are asked to audit the primary-source disclosure panel from 2018-Q3 through 2026-Q4 and evaluate the empirical persistence of retail losses.

---

## Problem 1: Cross-Sectional Distribution and Data Verification Audit (20 points)

Using `data/cfd-loss-rates-live.csv`:
1. Compute the sample size, mean, median, sample standard deviation, first quartile (Q1), third quartile (Q3), interquartile range (IQR), minimum, and maximum of `loss_rate_pct`. Identify the exact brokers at the minimum and maximum.
2. Count how many of the 31 brokers disclose a losing-account rate of at least 65% and at least 70%.
3. Inspect the `entity`, `second_read`, and `notes` columns. Identify which two brokers have `Regulator: Not confirmed` and explain why treating the minimum figure (51%) as a direct apples-to-apples UK FCA benchmark would bias a cross-broker comparison.

## Problem 2: Regulatory Regime Comparison (UK FCA vs. EU CySEC/BaFin) (20 points)

1. Parse the regulator label from the `notes` column (`FCA`, `CySEC`, `BaFin`, `Not confirmed`). Report the count, mean, median, and standard deviation of `loss_rate_pct` for each group.
2. Excluding the two unconfirmed entities, test whether EU-regulated entities (`CySEC` and `BaFin` combined) disclose a different mean retail loss rate than UK `FCA` entities using a Welch two-sample t-test (unequal variances). Report the difference in percentage points, standard error, t-statistic, and Welch degrees of freedom.
3. Interpret the statistical and economic result at the 5% significance level. What does the test imply about whether regulatory venue alone explains cross-broker loss rates?

## Problem 3: Longitudinal Data Hygiene and Time-Trend Estimation (25 points)

Using `data/cfd-loss-rates-history.csv`:
1. Verify the total number of broker-quarter rows, unique brokers, and quarter span. Construct a linear quarter index `t = 0` at `2018-Q3`, increasing by 1 per calendar quarter.
2. TradingLookup flags five broker histories for data-hygiene caveats: `eToro` (entity unclear), `AvaTrade` (entity unclear and 12 identical consecutive quarters), `Spreadex` (6 identical consecutive quarters), `Trading 212` (10 identical consecutive quarters), and `FxPro` (15 of 29 archived pages show two conflicting figures). Filter to the 13 unflagged brokers and report the remaining observation count.
3. Estimate three linear regressions of `loss_rate_pct` on `t`:
   - Model A: Pooled OLS across all 18 brokers (404 observations).
   - Model B: Pooled OLS across the 13 unflagged brokers.
   - Model C: Broker fixed-effects OLS (within-broker transformation) across the 13 unflagged brokers.
4. Report the quarterly slope (pp/quarter), annualized slope (pp/year), standard error, t-statistic, and `R^2` for each model. Explain why Model C's slope differs sharply from Model B's slope in an unbalanced historical panel.

## Problem 4: Rolling-Window Persistence (AR(1)) and Variance Decomposition (20 points)

Using the 13-broker unflagged panel from Problem 3:
1. Construct all strictly consecutive quarter pairs `(loss_rate_pct_{i,t-1}, loss_rate_pct_{i,t})` where `t - (t-1) = 1`. Report the number of pairs and estimate the AR(1) regression `y_{i,t} = alpha + phi * y_{i,t-1} + u_{i,t}`. Report `alpha`, `phi`, standard error of `phi`, t-statistic, `R^2`, and the implied stationary long-run mean `alpha / (1 - phi)`.
2. Explain mathematically why a trailing 12-month (4-quarter) rolling disclosure window mechanically induces high first-order autocorrelation (`phi` near 0.75 to 0.90) even if underlying quarterly retail P&L shocks are serially uncorrelated.
3. Perform a one-way ANOVA sum-of-squares decomposition (`SS_between / SS_total` vs. `SS_within / SS_total`) across both the full 18-broker panel and the 13-broker unflagged panel. What does the between-broker variance share imply about broker-specific client mix, spread costs, and product composition?

## Problem 5: Policy Synthesis Memo (15 points)

Compare each of the 13 unflagged brokers' earliest archived disclosure against its 2026 live disclosure in `cfd-loss-rates-live.csv`. Report the mean and median broker-level change (in percentage points) and identify the two brokers whose loss rates increased relative to their earliest archived quarter. In 150 to 250 words, write an evidence-based policy evaluation addressing whether ESMA/FCA mandatory risk warnings and leverage caps achieved consumer protection goals, citing exact figures from Problems 1 through 4.
