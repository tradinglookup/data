# 2027 True Cost of Getting Funded

> Version 2027.2, released 23 December 2026. Prices read 19 October 2026 to 23 December 2026.

**163 prop firm listings, 1,735 plans.** A firm with separate futures and forex programs counts twice. Every fee is from the firm's own pages. Our arithmetic on those fees is labelled `calc_` in the data.

## What we found

**1. For 86 of 163 listings, we could not work out one full price.** On 629 evaluation plans across all listings the price was there, but the pages we read did not say whether a fee is due after passing. That is a limit of what we found, not proof of a hidden fee.

**2. The first fee is only part of the cost.** This is the lowest full price per firm for one common account size.

| Market | Account size | Firms compared | Pass on the first try (median) | Pass on the third try (median) |
|---|---:|---:|---:|---:|
| Futures | $50,000 | 44 of 50 | $154.50 | $384.65 |
| Forex and CFD | $100,000 | 20 of 80 | $496.50 | $731.50 |
| Crypto | $100,000 | 9 of 28 | $549 | $1,647 |

On 12 of the 44 futures plans the price is monthly, and we count one month per try. A slower pass costs more.

Prices are what the page charged on the read date, so they include sale prices shown next to a higher list price: 1 of the forex plans and 2 of the futures plans in this table. At list prices the first-try median is $524 on forex and $157 on futures. In the whole dataset, 92 plans at 11 firms are at a sale price, and `list_price_usd` shows the price without the sale.

In proportion, the third-try cost rises less on forex, because 9 of the 20 plans charge most of the money only after you pass.

Stock firms are in the data, but too few can be compared for a median.

**3. A $5 start is not a $5 account.** On 51 plans at 13 firms, the first price is less than a quarter of the full cost. The median is $7 to start and $297 in full. These plans cost little to fail and most of the money is due only if you pass.

**4. The account size is not the money you can lose.** On the forex plans above, the median loss limit is $6,000 on a $100,000 account (13 firms). On futures it is $2,000 on $50,000 (42 firms). Each $100 of that room costs a median $6.55 on forex and $7.85 on futures.

**5. Bigger accounts cost less per dollar.** At 14 forex firms where we have a full price at all four sizes, each $1,000 of account costs a median $9.27 on a $10,000 account and $5.24 on a $100,000 one.

**6. A reset usually takes less cash than buying again.** It costs less on 163 of the 180 evaluation plans with a stated reset price, the same on 15 and more on 2.

## What it costs at the firms' own pass rates

7 firms publish a pass rate and have a plan we can price in full. Cost per funded account = price ÷ pass rate + activation fee. Cost per paid trader = that ÷ payout rate.

| Firm | Plan | Pass rate it publishes | Cost per funded account | Cost per paid trader |
|---|---|---:|---:|---:|
| E8 Markets | $100K Challenge | 17.7%, 1 Jan 2023–1 Mar 2024 | at least $2,248.59 | no payout rate published |
| Earn2Trade | Gauntlet Mini 50K | 8.89%, 2025 | $2,051.26 | $11,270.66 |
| MyFundedFutures | Builder 50K | 19.97%, period not stated | at least $766.15 | at least $1,954.46 |
| Take Profit Trader | Intraday 50K | 36.22%, 2025 (1 Jan–31 Dec) | $544.14 | no payout rate published |
| Topstep | Trading Combine 50K (No Activation Fee path) | 16.8%, Jan–Dec 2025 | $565.48 | at least $1,698.13 |
| Tradeify | Select 50K | 17.2%, Aug 2025–Jul 2026 | $1,011.63 | at least $3,549.57 |
| UProfit | Day Soft 50K, sale price $78, list price $130 | 22.45%, Q3 2024 | at least $347.44 | no payout rate published |

Firms are in A to Z order. The rates cover different periods and count different things, so do not rank firms by this table. "At least" means a rate counts people, who can hold more than one account. Every try is counted as a new purchase at the full price. Earn2Trade and Tradeify are priced on the cheapest plan we know their pass rate covers. Earn2Trade, Take Profit Trader and Tradeify sell cheaper resets, which would lower their figures. Monthly plans count one month per try. Earn2Trade's payout rate is the one for its LiveSim accounts.

## Simulated costs

Every number here comes from a computer model (study 1.2.1, `simulated-costs.csv`), not from real traders. The table covers the 76 plans that have a test and where the firm states the profit target, loss limits and payout minimum. Left out because the firm no longer sells it: EverFunded 2-Step 100K. Of the 153 plans used from the study, 73 have at least one rule we assumed, listed in `assumed_rules`, and 6 are instant accounts with no test. For every plan the study also assumes the number of profitable days before a payout: 5 on futures, 4 on the rest. On most plans it also assumes the profit needed for one. These two are not listed row by row. The cost column uses only the 29 plans where our stated-costs file also has the activation fee. For the others the model counts it as $0.

| Simulated trader | Simulated pass rate (median) | Simulated cost to first payout, as a multiple of the price (median) |
|---|---:|---:|
| Wins 45% of trades at 1.5 to 1, makes money | 82.56% | 1.7x |
| Wins 50% of trades at 1.3 to 1, makes money | 80.97% | 1.69x |
| Wins 55% of trades at 1.2 to 1, makes money | 89.51% | 1.54x |
| Wins 40% of trades at 1.5 to 1, no edge | 29.93% | 9.64x |

The traders who make money are not typical buyers. Compare any of these with the firms' own pass rates above.

## What this does not tell you

- Whether a firm pays. This is about cost only.
- What you will pay today. Prices are the ones on the page on the read date. Promo codes, taxes and add-ons are left out.
- The cost of time. A monthly plan is counted as one month per try, so slow passes cost more.
- What you get back. Many firms refund the fee with a later payout. The firm's own words are in `fee_refund_as_stated`, but no refund is taken off any total.

How it was built: METHOD.md. License: CC BY 4.0, credit TradingLookup (tradinglookup.com).
