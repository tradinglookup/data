# Instructor Solution Key 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading

**Reference Code:** `lab_02_prop_ruin_drawdown.ipynb` and `lab_02_prop_ruin_drawdown.Rmd`  
**Verified Snapshot:** `data/monte-carlo-pass-rates.csv` (154 plans; 61,600,000 simulated paths)  
**Study DOI, all versions:** `10.5281/zenodo.24827828`

**Corrected December 2026.** Version 1.1.0 of the dataset used wrong loss limits and rules for some firms. Do not reuse its figures. This lab uses version 1.2.1.

All numerical answers below are computed from `data/monte-carlo-pass-rates.csv` and the deterministic Python simulator (`seed = 20261130`). Note that in Problem 5, R's Mersenne Twister (`runif`) produces statistically equivalent pass rates within standard Monte Carlo error (~0.5-1.0 pp) of Python's `random.Random(20261130)`.

---

## Problem 1 Solution (20 points)

### 1.1 Baseline Summary (`balanced_50`, `n = 154` plans)

| Metric | Median | Mean | Min | Max |
|---|---:|---:|---:|---:|
| `headline_fee_usd` | $349.00 | $412.40 | $5.00 | $5,000.00 |
| `expected_total_cost_to_first_payout_usd` | $609.92 | $808.40 | $82.34 | $10,517.82 |
| `cost_multiplier` | 1.96x | 4.73x | 1.04x | 179.93x |
| `eval_pass_rate_pct` | 75.72% | 74.57% | 42.23% | 100.00% |
| `first_payout_prob_pct` | 58.17% | 59.12% | 18.16% | 96.62% |

### 1.2 Spearman Rank Correlations
- `Spearman(headline_fee_usd, expected_total_cost_to_first_payout_usd) = +0.6594` (Pearson `+0.8654`)
- `Spearman(headline_fee_usd, cost_multiplier) = -0.5611` (plans with low headline fees tend to have lower payout probabilities or later fees)
- `Spearman(max_drawdown_pct, first_payout_prob_pct) = +0.8429` (the wider the loss limit, the higher the simulated chance of a payout)

### 1.3 Activation Fees and Top 5 Multipliers
- **Plans with `activation_fee_usd > 0`:** 16 of 154 (10.4%), median activation fee $134.50, median `cost_multiplier = 4.43x`.
- **Plans with `activation_fee_usd == 0`:** 138 of 154 (89.6%), median `cost_multiplier = 1.54x`. For 64 of these no activation fee was stated (`activation_fee` in `modeled_fields`), so their cost is a minimum.
- **Top 5 highest cost multipliers:**
  1. `Goat Funded Trader` (`Pay Later 100K`): headline $5.00, activation $598.00, expected cost $899.67, **179.93x**.
  2. `FTUK` (`Flex Challenge 100K`): headline $9.00, activation $672.00, expected cost $1,027.84, **114.20x**.
  3. `Blue Guardian` (`Buy Now Pay Later 100K`): headline $10.00, activation $686.00, expected cost $894.95, **89.49x**.
  4. `PipFarm` (`Pay With Profits 100K`): headline $79.00, no activation fee stated (counted as $0), expected cost $1,597.06, **20.22x**. The firm takes a fee from the first payout. It depends on the risk tier, and the model assumes $1,500 (`payout_fee_usd`).
  5. `Crypto Fund Trader` (`Break 100K`): headline $199.00, activation $328.00, expected cost $1,711.52, **8.60x**.
- **Pricing mechanism:** these plans charge a small part of the price at the start and most of it after passing or from the first payout, so the headline fee is a poor base for a multiple.

**Grading Rubric (20 pts):** 6 pts summary table, 6 pts rank correlations, 8 pts activation-fee split and top-5 explanation.

---

## Problem 2 Solution (25 points)

### 2.1 Breakdown by Drawdown Type

| `drawdown_type` | `n` | Eval Pass Median | First-Payout Median | First-Payout Mean | Cost Multiplier Median | Headline Fee Median | Expected Cost Median |
|---|---:|---:|---:|---:|---:|---:|---:|
| `static` | 79 | 87.22% | 82.04% | 77.26% | 1.22x | $521.00 | $629.25 |
| `eod_trailing` | 47 | 59.37% | 35.87% | 36.90% | 2.66x | $167.00 | $446.08 |
| `balance_trailing` | 14 | 67.83% | 50.45% | 51.73% | 2.02x | $424.00 | $1,057.97 |
| `intraday_trailing` | 14 | 57.05% | 33.23% | 38.75% | 3.31x | $212.00 | $734.45 |
| **All trailing combined** | **75** | **61.43%** | **36.45%** | **40.01%** | **2.66x** | **$179.00** | **$585.16** |

### 2.2 Welch Two-Sample t-Test (`static` vs. `trailing` `first_payout_prob_pct`)
- **Static mean (`n = 79`):** 77.26%
- **Trailing mean (`n = 75`):** 40.01%
- **Difference (static - trailing):** +37.25 percentage points
- **Welch t-statistic:** `t = 15.51` (`df = 151.4`)

The groups also differ in market, fee and target, so the difference is not the effect of the drawdown rule alone.

### 2.3 Market Stratification

| Market | `n` | Median Headline Fee | Median Expected Cost | Median First-Payout Prob | Median Cost Multiplier |
|---|---:|---:|---:|---:|---:|
| `forex` | 76 | $499.00 | $641.33 | 81.83% | 1.23x |
| `futures` | 48 | $156.00 | $431.82 | 35.82% | 2.72x |
| `crypto` | 25 | $528.00 | $906.61 | 68.02% | 1.47x |
| `stocks` | 5 | $399.00 | $891.84 | 43.97% | 2.27x |

Futures plans have the lowest median fee ($156.00, against $499.00 for forex), but 45 of the 48 have a trailing drawdown. Their median first-payout probability is 35.82% (against 81.83% for forex), so more attempts are needed and the multiple is higher. The median expected cost is still lower ($431.82 against $641.33). The futures accounts are mostly $50,000 and the forex ones mostly $100,000.

**Grading Rubric (25 pts):** 9 pts drawdown table, 8 pts Welch t-test, 8 pts market stratification and economic explanation.

---

## Problem 3 Solution (15 points)

- **`measured` plans (`n = 80`):** median `first_payout_prob_pct = 69.36%`, median `cost_multiplier = 1.44x`.
- **`partial_modeled` plans (`n = 74`):** median `first_payout_prob_pct = 38.20%`, median `cost_multiplier = 2.55x`.
- **Methodological explanation:** when a firm's pages leave out a profit target, a daily loss limit or a payout minimum, the study fills in an assumption and names it in `modeled_fields`. Futures plans make up 38 of the 74 `partial_modeled` plans and 10 of the 80 `measured` ones, so the two groups differ in market as well as in completeness. Among `measured` plans alone, the median first-payout probability is 81.22% for the 52 static plans and 48.44% for the 28 trailing ones, so the gap is not produced by the assumptions alone.

**Grading Rubric (15 pts):** 6 pts exact counts and medians, 9 pts methodological reasoning on imputation vs. selection confounding.

---

## Problem 4 Solution (20 points)

### 4.1 Profile Medians Across 154 Plans
- `conservative_45` (0.50% risk, +0.125R EV): **56.60%**
- `balanced_50` (0.75% risk, +0.150R EV): **58.17%**
- `aggressive_55` (1.00% risk, +0.210R EV): **67.09%**

### 4.2 Plans Where the Higher-Expectancy Profile Does Worse (`n = 1` of 154)

| Firm Name | `drawdown_type` | `max_drawdown_pct` | `conservative_45` | `aggressive_55` | Delta (pp) |
|---|---|---:|---:|---:|---:|
| `Vanquish Trader` | `intraday_trailing` | 3.0% | 20.92% | 17.81% | -3.11 |

### 4.3 Theoretical Explanation
The risk cut keeps every trader at least three losses away from the loss limit, so the aggressive profile never trades at 1.00% on the plans where that would hurt most. That is why only one plan is left.

The effect itself comes from the barrier. With a 3.0% limit, risking 1.00% per trade leaves room for 3 losses, and risking 0.50% leaves room for 6. In a gambler's ruin problem with drift, the chance of ruin falls roughly exponentially in `mu * B / sigma^2`, where `B` is the distance to the barrier. For a given edge, doubling the bet doubles the drift `mu` but quadruples the variance `sigma^2`, so the ratio halves. A better edge can offset this, and on most plans here it does.

**Grading Rubric (20 pts):** 4 pts profile medians, 8 pts identifying the plan with exact figures, 8 pts drift-vs-variance / barrier-width explanation.

---

## Problem 5 Solution (20 points)

### 5.1 Deterministic Python Monte Carlo Output (5,000 paths, 8% target, 5% max DD, Balanced profile, seed `20261130`)

| Drawdown Architecture | Pass Rate (%) | Ruin Rate (%) | Median Days to Pass | Penalty vs. Static (pp) |
|---|---:|---:|---:|---:|
| `static` | 81.62% | 18.38% | 16.0 | 0.00 |
| `eod_trailing` | 61.40% | 38.60% | 13.0 | -20.22 |
| `balance_trailing` | 56.88% | 43.12% | 12.0 | -24.74 |
| `intraday_trailing` | 55.82% | 44.18% | 12.0 | -25.80 |

### 5.2 Incremental Penalties
- `static` to `eod_trailing`: **-20.22 percentage points** (81.62% to 61.40%).
- `eod_trailing` to `balance_trailing`: a further **-4.52 points** (61.40% to 56.88%).
- `balance_trailing` to `intraday_trailing`: a further **-1.06 points** (56.88% to 55.82%). The size of this step depends on the assumed +0.25R of open profit.

### 5.3 Intuition
Under `static` drawdown, a 4% gain widens the cushion to 9% (from 104 down to 95). Under `eod_trailing`, a new end-of-day high raises the floor, so the cushion at the open is never more than 5%. Under `balance_trailing`, a winning trade raises the floor at once, so losses later the same day count against the higher level. Under `intraday_trailing`, open profit raises it too, even on a trade that ends in a loss. Median days to pass fall from 16 (`static`) to 12 (`intraday_trailing`) because trailing rules remove more of the slow paths, and the paths that survive are the quick ones.

**Grading Rubric (20 pts):** 8 pts simulator implementation and verified results, 6 pts exact penalty decomposition, 6 pts conceptual explanation including survivor-speed selection effect.
