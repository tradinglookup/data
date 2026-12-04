# Instructor Solution Key 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading

**Reference Code:** `lab_02_prop_ruin_drawdown.ipynb` and `lab_02_prop_ruin_drawdown.Rmd`  
**Verified Snapshot:** `data/monte-carlo-pass-rates.csv` (148 plans; 44,400,000 simulated paths)  
**Archival DOI:** `10.5281/zenodo.24400039`

All numerical answers below are verified directly against `data/monte-carlo-pass-rates.csv` and the deterministic Python simulator (`seed = 20261130`). Note that in Problem 5, R's Mersenne Twister (`runif`) produces statistically equivalent pass rates within standard Monte Carlo error (~0.5-1.0 pp) of Python's `random.Random(20261130)`.

---

## Problem 1 Solution (20 points)

### 1.1 Baseline Summary (`balanced_50`, `n = 148` plans)

| Metric | Median | Mean | Min | Max |
|---|---:|---:|---:|---:|
| `headline_fee_usd` | $300.12 | $400.32 | $5.00 | $5,000.00 |
| `expected_total_cost_to_first_payout_usd` | $607.68 | $750.69 | $51.76 | $10,551.79 |
| `cost_multiplier` | 1.83x | 5.84x | 1.01x | 150.62x |
| `eval_pass_rate_pct` | 76.12% | 76.36% | 41.37% | 100.00% |
| `first_payout_prob_pct` | 65.96% | 62.53% | 17.29% | 98.42% |

### 1.2 Spearman Rank Correlations
- `Spearman(headline_fee_usd, expected_total_cost_to_first_payout_usd) = +0.7081` (Pearson `+0.8839`)
- `Spearman(headline_fee_usd, cost_multiplier) = -0.5533` (strongly negative: low advertised headline fees are systematically paired with high failure rates or deferred activation fees)
- `Spearman(max_drawdown_pct, first_payout_prob_pct) = +0.9047` (drawdown allowance is the single strongest monotonic predictor of first-payout survival)

### 1.3 Activation-Fee Distortion and Top 5 Multipliers
- **Plans with `activation_fee_usd > 0`:** 22 of 148 (14.9%), median activation fee $148.50, median `cost_multiplier = 4.75x`.
- **Plans with `activation_fee_usd == 0`:** 126 of 148 (85.1%), median `cost_multiplier = 1.49x`.
- **Top 5 highest cost multipliers:**
  1. `Fundedbit` (`Fast Track 100K`): headline $5.00, activation $549.00, expected cost $753.11, **150.62x** (59.49% first-payout prob).
  2. `Goat Funded Trader` (`Pay Later 100K`): headline $5.00, activation $598.00, expected cost $637.94, **127.59x** (87.49% first-payout prob).
  3. `FTUK` (`Flex Challenge 100K`): headline $9.00, activation $672.00, expected cost $854.98, **95.00x** (65.27% first-payout prob).
  4. `AquaFunded` (`Pay After Pass 100K`): headline $5.00, activation $358.00, expected cost $394.08, **78.82x** (87.37% first-payout prob).
  5. `Blue Guardian` (`Buy Now Pay Later 100K`): headline $10.00, activation $686.00, expected cost $736.35, **73.63x** (89.00% first-payout prob).
- **Pricing mechanism:** "Pay-after-pass" / "buy-now-pay-later" plans shift almost the entire economic fee from the headline entry price ($5-$10) into a mandatory post-pass activation fee ($358-$686), creating extreme headline-to-expected cost multipliers even when evaluation pass rates are high.

**Grading Rubric (20 pts):** 6 pts summary table, 6 pts rank correlations, 8 pts activation-fee split and top-5 explanation.

---

## Problem 2 Solution (25 points)

### 2.1 Breakdown by Drawdown Type

| `drawdown_type` | `n` | Eval Pass Median | First-Payout Median | First-Payout Mean | Cost Multiplier Median | Headline Fee Median | Expected Cost Median |
|---|---:|---:|---:|---:|---:|---:|---:|
| `static` | 75 | 90.14% | 85.08% | 79.42% | 1.22x | $529.00 | $634.81 |
| `eod_trailing` | 64 | 61.16% | 37.60% | 46.63% | 2.68x | $169.50 | $484.56 |
| `intraday_trailing` | 9 | 56.64% | 31.15% | 34.94% | 3.19x | $300.00 | $902.82 |
| **All trailing combined** | **73** | **61.16%** | **37.60%** | **45.19%** | **2.69x** | **$172.00** | **$503.56** |

### 2.2 Welch Two-Sample t-Test (`static` vs. `trailing` `first_payout_prob_pct`)
- **Static mean (`n = 75`):** 79.42%
- **Trailing mean (`n = 73`):** 45.19%
- **Difference (static - trailing):** +34.23 percentage points
- **Welch t-statistic:** `t = 12.97` (`df = 142.1`, `p < 10^-25`)

### 2.3 Market Stratification

| Market | `n` | Median Headline Fee | Median Expected Cost | Median First-Payout Prob | Median Cost Multiplier |
|---|---:|---:|---:|---:|---:|
| `forex` | 73 | $499.00 | $615.50 | 83.18% | 1.22x |
| `futures` | 47 | $159.00 | $416.46 | 36.20% | 2.76x |
| `crypto` | 23 | $495.00 | $890.34 | 68.32% | 1.48x |
| `stocks` | 5 | $399.00 | $773.26 | 34.40% | 2.91x |

Futures prop firms advertise much lower upfront subscription/evaluation fees ($159.00 median vs. $499.00 for forex), but they rely predominantly on tighter trailing drawdowns (`eod_trailing` and `intraday_trailing`) and post-pass activation fees. Consequently, their median first-payout probability is 36.20% (vs. 83.18% in forex), forcing roughly 2.76x expected attempts and compressing the real cost gap to $416.46 vs. $615.50.

**Grading Rubric (25 pts):** 9 pts drawdown table, 8 pts Welch t-test, 8 pts market stratification and economic explanation.

---

## Problem 3 Solution (15 points)

- **`measured` rulebooks (`n = 52`):** median `first_payout_prob_pct = 77.02%`, median `cost_multiplier = 1.30x`.
- **`partial_modeled` rulebooks (`n = 96`):** median `first_payout_prob_pct = 48.20%`, median `cost_multiplier = 2.24x`.
- **Methodological explanation:** Many futures and smaller prop firms omit explicit daily loss limits, consistency thresholds, or payout minimums from public landing pages, requiring transparent market-standard fallbacks (`modeled_fields`). Because `partial_modeled` plans disproportionately cluster in trailing-drawdown futures programs, pooling without checking `rule_completeness` risks confounding fallback modeling assumptions with actual market structure. Verifying that the static-vs-trailing gap holds within `measured` plans confirms the result is not an artifact of imputation.

**Grading Rubric (15 pts):** 6 pts exact counts and medians, 9 pts methodological reasoning on imputation vs. selection confounding.

---

## Problem 4 Solution (20 points)

### 4.1 Profile Medians Across 148 Plans
- `conservative_45` (0.50% risk, +0.125R EV): **67.55%**
- `balanced_50` (0.75% risk, +0.150R EV): **65.96%**
- `aggressive_55` (1.00% risk, +0.210R EV): **73.08%**

### 4.2 Complete List of Variance-Paradox Plans (`n = 5` of 148)

| Firm Name | `drawdown_type` | `max_drawdown_pct` | `conservative_45` | `aggressive_55` | Delta (pp) |
|---|---|---:|---:|---:|---:|
| `Sure Leverage Funding` | `static` | 4.0% | 78.94% | 27.15% | -51.79 |
| `SizeProp` | `static` | 3.0% | 48.06% | 7.18% | -40.88 |
| `Trade The Pool` | `eod_trailing` | 4.0% | 36.57% | 4.27% | -32.30 |
| `Topstep` | `eod_trailing` | 4.0% | 35.88% | 6.17% | -29.71 |
| `TradeDay` | `intraday_trailing` | 8.0% | 73.94% | 73.11% | -0.83 |

### 4.3 Theoretical Explanation
Under a 3.0% to 4.0% drawdown barrier, risking 1.00% per trade reduces the trader's absorbing-barrier buffer to just 3 or 4 consecutive losses (`B = 3R` to `4R`), whereas risking 0.50% doubles the discrete buffer to 6 to 8 losses (`B = 6R` to `8R`). In barrier-crossing / gambler's ruin problems, ruin probability decays roughly exponentially in the ratio of drift-to-variance multiplied by barrier width (`mu * B / sigma^2`). Doubling bet size doubles drift `mu` but quadruples variance `sigma^2`, halving the effective drift-to-variance ratio and sharply raising early-ruin probability whenever the buffer `B` is narrow or paired with daily loss limits (e.g., 2% daily stop on a 3%-4% max drawdown).

**Grading Rubric (20 pts):** 4 pts profile medians, 8 pts identifying all 5 plans with exact figures, 8 pts drift-vs-variance / barrier-width explanation.

---

## Problem 5 Solution (20 points)

### 5.1 Deterministic Python Monte Carlo Output (5,000 paths, 8% target, 5% max DD, Balanced profile, seed `20261130`)

| Drawdown Architecture | Pass Rate (%) | Ruin Rate (%) | Median Days to Pass | Penalty vs. Static (pp) |
|---|---:|---:|---:|---:|
| `static` | 81.62% | 18.38% | 16.0 | 0.00 |
| `eod_trailing` | 61.40% | 38.60% | 13.0 | -20.22 |
| `intraday_trailing` | 56.88% | 43.12% | 12.0 | -24.74 |

### 5.2 Incremental Stopping-Time Penalties
- Moving from `static` to `eod_trailing` lowers pass probability by **-20.22 percentage points** (from 81.62% to 61.40%), more than doubling ruin frequency (18.38% to 38.60%).
- Moving from `eod_trailing` to `intraday_trailing` imposes a further **-4.52 percentage-point** penalty (61.40% to 56.88%, or **-24.74 pp** total relative to `static`).

### 5.3 Intuition for Intraday Trailing Asymmetry
Under `static` drawdown, earning +4% expands the trader's cushion to 9% above liquidation (from 104 down to 95). Under `eod_trailing`, any new end-of-day equity high permanently raises the floor so the cushion never exceeds 5% (from 104 down to 99). Under `intraday_trailing`, even a transient winning trade inside the day ratchets the high-water mark immediately: a trader who starts at 100, reaches +2% on Trade 1, and loses Trade 2 and Trade 3 permanently loses buffer equal to the intraday peak rather than the closed daily balance. Furthermore, notice that median days to pass falls from 16 days (`static`) to 12 days (`intraday_trailing`): trailing rules disproportionately eliminate slower, mean-reverting equity trajectories, leaving only lucky rapid-ascent paths among survivors.

**Grading Rubric (20 pts):** 8 pts simulator implementation and verified results, 6 pts exact penalty decomposition, 6 pts conceptual explanation including survivor-speed selection effect.
