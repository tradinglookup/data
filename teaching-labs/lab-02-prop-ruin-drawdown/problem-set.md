# Problem Set 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading

**Dataset:** `data/monte-carlo-pass-rates.csv` (148 firm plans; 44,400,000 simulated paths)  
**Starter Templates:** `lab_02_prop_ruin_drawdown.ipynb` (Python) or `lab_02_prop_ruin_drawdown.Rmd` (R)  
**Total Points:** 100  
**Canonical Data Documentation:** https://tradinglookup.com/prop-firms/pass-probability-study/ | https://tradinglookup.com/data/

---

## Background

Retail proprietary trading firms market low headline evaluation fees ($5 to $5,000) while imposing multi-stage profit targets, maximum drawdown rules (`static`, `eod_trailing`, or `intraday_trailing`), consistency limits, and post-pass activation fees. Because an unsuccessful evaluation requires purchasing a new evaluation, the true economic cost to reach a first payout is a stopping-time expectation rather than the advertised headline fee.

The bundled dataset `data/monte-carlo-pass-rates.csv` reports fixed-seed Monte Carlo simulation outputs (100,000 paths per firm per trader profile; 44.4 million total paths) across 148 firm plans under three positive-expectancy trader profiles:
- `conservative_45`: 45% win rate, 1.5R reward (+0.125R EV), 0.50% risk per trade.
- `balanced_50` (baseline columns): 50% win rate, 1.3R reward (+0.150R EV), 0.75% risk per trade.
- `aggressive_55`: 55% win rate, 1.2R reward (+0.210R EV), 1.00% risk per trade.

---

## Problem 1: Headline Fee Illusion and Activation-Fee Distortion (20 points)

Using `data/monte-carlo-pass-rates.csv` under the baseline Balanced profile:
1. Compute the median, mean, minimum, and maximum for `headline_fee_usd`, `expected_total_cost_to_first_payout_usd`, `cost_multiplier`, `eval_pass_rate_pct`, and `first_payout_prob_pct` across all 148 plans.
2. Compute the Spearman rank correlations for:
   - `headline_fee_usd` vs. `expected_total_cost_to_first_payout_usd`
   - `headline_fee_usd` vs. `cost_multiplier`
   - `max_drawdown_pct` vs. `first_payout_prob_pct`
3. Split the 148 plans by whether `activation_fee_usd > 0`. Report the count, percentage of plans, median activation fee among fee-charging plans, and the median `cost_multiplier` for both groups. List the top 5 highest `cost_multiplier` plans and explain the pricing structure behind them.

## Problem 2: Static vs. Trailing Drawdown Stopping-Time Penalty (25 points)

1. Group the 148 plans by `drawdown_type` (`static`, `eod_trailing`, `intraday_trailing`). For each group, report the count (`n`), median `eval_pass_rate_pct`, median and mean `first_payout_prob_pct`, median `cost_multiplier`, median `headline_fee_usd`, and median `expected_total_cost_to_first_payout_usd`.
2. Combine `eod_trailing` and `intraday_trailing` into a single `trailing` group (`n = 73`) and perform a Welch two-sample t-test comparing `first_payout_prob_pct` between `static` (`n = 75`) and `trailing` (`n = 73`). Report both group means, the difference in percentage points, t-statistic, and Welch degrees of freedom.
3. Stratify the dataset by `market` (`forex`, `futures`, `crypto`, `stocks`) and explain why futures plans have the lowest median `headline_fee_usd` ($159.00) yet a much higher median `cost_multiplier` (2.76x) than forex plans (1.22x).

## Problem 3: Rule Completeness Sensitivity Check (15 points)

Inspect the `rule_completeness` and `modeled_fields` columns.
1. Report the number of `measured` plans versus `partial_modeled` plans, along with each group's median `first_payout_prob_pct` and median `cost_multiplier`.
2. Explain why researchers must check whether empirical findings persist within the `measured`-only subsample (`n = 52`) rather than relying solely on pooled results when commercial firms omit key contract parameters from public webpages.

## Problem 4: The Over-Betting Variance Paradox (20 points)

1. Compare the median first-payout probability across all 148 plans under `conservative_45_first_payout_pct`, `first_payout_prob_pct` (`balanced_50`), and `aggressive_55_first_payout_pct`.
2. Identify every plan in the 148-plan dataset where `aggressive_55_first_payout_pct < conservative_45_first_payout_pct`. List the firm name, `drawdown_type`, `max_drawdown_pct`, both payout probabilities, and the percentage-point decline.
3. Explain theoretically (in terms of Kelly fraction, barrier proximity, and drawdown variance) how a strategy with +68% higher per-trade mathematical expectancy (+0.210R vs. +0.125R) can suffer an over 30 percentage-point drop in survival probability when risk per trade doubles from 0.50% to 1.00%.

## Problem 5: Controlled Pure-Code Monte Carlo Experiment (20 points)

Implement (or execute from the starter notebook) a fixed-seed (`20261130`) discrete-time Monte Carlo simulator evaluating a single-stage challenge with **8.0% profit target**, **5.0% maximum drawdown**, **50% win rate**, **1.3R reward**, **0.75% risk per trade**, **3 trades per day**, and **250-day maximum horizon** across **5,000 paths** for each of the three drawdown definitions (`static`, `eod_trailing`, `intraday_trailing`).
1. Report the simulated pass rate, ruin rate, and median days to pass for each of the three drawdown architectures.
2. Quantify the exact percentage-point pass-rate reduction caused by moving from `static` to `eod_trailing`, and the incremental penalty of moving from `eod_trailing` to `intraday_trailing`.
3. Explain intuitively why `intraday_trailing` penalizes winning trades that pull back before session close, even when end-of-day equity is positive.
