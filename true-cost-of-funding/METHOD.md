# Method

## Three kinds of number, kept apart

| File | What is in it | Kind |
|---|---|---|
| `stated-costs.csv` | One row per plan. Fees, split, loss limit and refund words from the firm's own pages | Measured. `calc_` columns are our arithmetic (judged) |
| `firm-rate-costs.csv` | Firms that publish a pass rate, priced at that rate | The firm's rate is measured. `calc_` columns are judged |
| `simulated-costs.csv` | Results of the pass probability study | Simulated (`sim_` columns). Not real traders. `input_` columns are the fees fed into the model, and `assumed_rules` lists rules the firm did not state |

No file mixes stated and simulated costs. The build refuses pass probability study 1.1.0 and older, because that run used wrong loss limits for several firms and out-of-date fees. This build uses 1.3.1. The copy of version 2027.3 on Zenodo used study 1.3.0. That study left out the $75 OneUp Trader charges after you pass, so OneUp's simulated cost there is too low. It also ran PipFarm's older plan and TX3 Funding's older price.

## Sources

The four published ledgers in `data/published/`: `futures-prop-us.csv`, `prop-forex.csv`, `prop-crypto.csv` and `prop-stocks.csv`. They hold the firm's words, page and read date behind each fee. Loss limits also come from the `futures-prop-limits` and `forex-prop-limits` files in `data/processed/`, and pass rates from `prop-firm-published-rates.csv`.

Not used: the change log. Some of its price rises are changes in our own reading, not in the firm's price.

## The sums

| Column | Sum |
|---|---|
| `calc_total_first_try_usd` | price + activation fee. One billing month on monthly plans |
| `calc_next_try_usd` | the reset fee if it is stated and lower than the price, otherwise the price |
| `calc_total_third_try_usd` | first-try total + 2 × next try |
| `calc_price_share_of_total_pct` | price ÷ first-try total |
| `calc_cost_per_1000_account_usd` | first-try total ÷ account size × 1,000 |
| `calc_cost_per_100_loss_room_usd` | first-try total ÷ loss limit × 100 |
| `calc_profit_to_recover_usd` | first-try total ÷ the trader's share of the first payout |
| `calc_cost_per_funded_account_usd` | price ÷ the firm's pass rate + activation fee. Every try is a new purchase, so a cheaper reset (`reset_fee_usd`) would lower it. Monthly plans count one month per try |
| `calc_cost_per_paid_trader_usd` | that ÷ the firm's payout rate |

## Rules

1. **Blank means we found no clear figure from the firm for that plan.** No gap is filled with a typical value. If any part of a total is missing, the total is blank and `calc_total_missing` says why.
2. **Prices are without a promo code.** Where a page shows only a code price, the plan has no price here. This includes a page whose only price is marked "price with coupon". A sale price shown next to a higher list price counts as the price on the day we read it. Most pages do not say how long the sale lasts. If the page does not say whether the lower price needs a code, and the firm's other discounts do need one, we use the list price. Then `price_basis` says "firm's sale price", `list_price_usd` gives the price without the sale, and `calc_total_first_try_at_list_usd` uses it.
3. **A $0 activation fee needs the firm's own words.** Either the plan's quote says so, or Claude has read a sentence on the firm's page and noted which plans it covers (`readings/activation.csv`). If the sentence is gone from the ledger or the saved page, the reading stops applying. Lines that our page reader writes itself do not count, because some of them show $0 when the reader found no fee.
4. **Refunds are quoted, never subtracted.** Many depend on a later payout.
5. **Plans with a cost we can't size have no total:** a balance taken from payouts, or a separate monthly fee.
6. **The first payout split** is blank when the firm gives only a ceiling ("up to 90%") or a choice.
7. **Resets for the funded stage** are not used as the price of another evaluation (FTUK, Crypto Fund Trader).

## Comparing firms

Each firm gets one plan: the evaluation plan with the lowest first-try total at $50,000 (futures) or $100,000 (the others). It is the lowest total, not the lowest first price. Medians count each firm once, so a firm with 60 plans has no extra weight. Instant funding plans are in the data but not in these medians.

## Limits

- Firms with a full total are not a random sample. They are the ones whose pages answer the question.
- Read dates differ by plan (`price_read_on`). The oldest are from October 2026.
- A monthly plan is counted as one month per try, so its totals are minimums.
- A firm's pass rate is an average across many buyers and usually several plans. It is not one person's odds, and not the rate for the one plan priced here. It can also be older than that plan.
- Where a firm names the plans in its pass rate, we price only those plans. Earn2Trade's rate leaves out Access, and Tradeify's page does not say if Growth Gauntlet counts, so neither is used (`pass-rate-plans.json` in rebuild.zip).
- The price the simulation used (`input_price_usd`) can differ from the one in stated-costs.csv, because of a sale, a later correction or a price we no longer hold.
- Some payout rates count people while pass rates count evaluations. The cost per paid trader is then a minimum.

## Rebuild

`rebuild.zip` in the release holds the script, the tests and every input file. Unzip it and run these from its top folder.

```
python3 packages/true-cost-of-funding/build.py
python3 packages/true-cost-of-funding/test_build.py
python3 packages/true-cost-of-funding/build.py --check
```

Python 3.10 or later, no other packages, no network. `out/SHA256SUMS` identifies the build.
