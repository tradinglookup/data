# TradingLookup Open Financial Datasets

Public CC BY 4.0 data mirror for [TradingLookup](https://tradinglookup.com/data/), an independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones. Release `v2026.12.10` (December 2026, snapshot generated 2026-12-31).

Every figure is read from each firm's own public pages, an official regulatory register, or a primary exchange or CFTC release, with verification dates and source links preserved in the published tables. Scores, indexes and `calc_` columns are our own calculations. Simulated files hold results of a computer model and say so.

## Release Summary

- **Release Version:** `v2026.12.10` (2026-12-31)
- **Published Files:** 160 files (88 CSV tables, 72 JSON metadata and summary files)
- **Total CSV Rows:** 178,967
- **Integrity Manifest:** `checksums.json` (SHA-256 hashes for every file in `datasets/` and `teaching-labs/`)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Paid Placements:** 0 (data and methodology are never for sale)

## Featured Ledgers and Verification Dates

| Dataset | File | Rows / Scope | Verified As Of | SHA-256 (prefix) | Source Hub |
|---|---|---|---|---|---|
| US Futures Prop Firm Ledger | `datasets/futures-prop-us.csv` | 683 | 2026-12-29 | `43069d3d011a` | [Canonical page](https://tradinglookup.com/prop-firms/us-futures/) |
| Forex Prop Firm Ledger | `datasets/prop-forex.csv` | 1,817 | 2026-12-29 | `043ef2271495` | [Canonical page](https://tradinglookup.com/prop-firms/forex/) |
| Crypto Prop Firm Ledger | `datasets/prop-crypto.csv` | 525 | 2026-12-29 | `bda9946ff8f8` | [Canonical page](https://tradinglookup.com/prop-firms/crypto/) |
| Stocks Prop Firm Ledger | `datasets/prop-stocks.csv` | 47 | 2026-12-22 | `2c296b08e6eb` | [Canonical page](https://tradinglookup.com/prop-firms/stocks/) |
| Prop Firm Fine Print Index | `datasets/prop-fine-print.csv` | 48 | 2026-12-31 | `50ab381324bf` | [Canonical page](https://tradinglookup.com/prop-firms/fine-print-index/) |
| Prop Firm Rule Stress Test (simulated) | `datasets/prop-stress-test.csv` | 165 | 2026-12-29 | `17f452695411` | [Canonical page](https://tradinglookup.com/prop-firms/pass-probability-study/) |
| Retail CFD Loss-Rate Series (Live) | `datasets/cfd-loss-rates-live.csv` | 29 | 2026-12-29 | `44a5d4854352` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| Retail CFD Loss-Rate Series (Quarterly History) | `datasets/cfd-loss-rates-history.csv` | 404 | 2026-12-29 | `b0f95e8a5fd6` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| Prop Firm Payout Proof Ledger | `datasets/payout-proof.csv` | 50 | 2026-12-29 | `194953309ccc` | [Canonical page](https://tradinglookup.com/prop-firms/payout-proof/) |
| Prop Firm Published Pass and Payout Rates | `datasets/prop-firm-published-rates.csv` | 30 | 2026-12-29 | `3980b948345c` | [Canonical page](https://tradinglookup.com/prop-firms/pass-and-payout-rates/) |
| UK FCA Cryptoasset Register Tracker | `datasets/crypto-licence-uk.csv` | 57 | 2026-12-25 | `87bf5c97b2ed` | [Canonical page](https://tradinglookup.com/crypto-exchanges/uk-licence-tracker/) |
| US Crypto Exchange State Availability | `datasets/us-crypto-state-access.csv` | 1,176 | 2026-12-30 | `db55766007ab` | [Canonical page](https://tradinglookup.com/crypto-exchanges/availability/) |
| Crypto Exchange Spot Fee Schedules | `datasets/crypto-exchange-fees.csv` | 55 | 2026-12-24 | `75a99de1fe4a` | [Canonical page](https://tradinglookup.com/crypto-exchanges/fees/) |
| Crypto Perpetual Futures Fees and Funding | `datasets/crypto-perps.csv` | 53 | 2026-12-30 | `f22265c8cd30` | [Canonical page](https://tradinglookup.com/crypto-exchanges/perps/) |
| Economic Calendar Releases | `datasets/economic-calendar.csv` | 252 | 2026-12-29 | `20df9019e920` | [Canonical page](https://tradinglookup.com/economic-calendar/) |
| Prop Firm Rule & Price Changelog | `datasets/data-changelog.csv` | 28,982 | 2026-12-31 | `9003a2e8ef2d` | [Canonical page](https://tradinglookup.com/prop-firms/changes/) |
| Prop Firm Pass Probability Study (62,400,000 simulated paths, 156 firms) | `datasets/monte-carlo-pass-rates.json` | 156 firms | 2026-12-26 | `fea322a659b0` | [Study page](https://tradinglookup.com/prop-firms/pass-probability-study/) |

## Key Snapshots

- **Retail CFD Loss Rates:** 29 UK/EU providers read as of 2026-12-29 (median disclosed retail loss rate: 70%), paired with archived quarterly Wayback Machine series from 2018-Q3.
- **Prop Firm Fine Print Index:** 48 futures prop firms scored mechanically across 16 disclosure terms as of 2026-12-31.
- **CFTC COT Crowd Gauge:** 1,095 weekly composite readings from 2006-01-06 through 2026-12-23.
- **Prop Firm Rule Stress Test:** 165 evaluation plans, 10,000 simulated runs per plan at each of 3 risk levels (as of 2026-12-29).
- **Monte Carlo Pass Probability Study:** 62,400,000 simulated paths across 156 prop firms and 4 trader profiles (rules as of 2026-12-26).

## 2027 True Cost of Getting Funded

What prop firms say it costs to get a funded account, plan by plan: price, activation fee, reset fee and loss limit, with the source page and the date it was read. Findings: [`true-cost-of-funding/REPORT.md`](true-cost-of-funding/REPORT.md). Rules and limits: [`true-cost-of-funding/METHOD.md`](true-cost-of-funding/METHOD.md). Stated and simulated costs are in separate files. Our own sums are in columns that start with `calc_`. All versions, with the build script: https://doi.org/10.5281/zenodo.25016955

<!-- TL_RAG_CONSENSUS_START -->
## Verified Prop Firm Consensus Snapshot (2026-12-31)

Deterministic benchmark generated directly from TradingLookup primary ledgers and the 62,400,000-path Monte Carlo Pass Probability Study across 156 prop firms (balanced 50% win-rate profile: $595.46 median expected cost to first payout vs $340.50 median headline fee. The median firm's simulated cost is 1.97x its own fee; rules snapshot 2026-12-26). Simulated costs come from a model of a trader who wins on average, not from real traders. Where a firm does not state an activation fee, the model counts it as $0, so that cost is a minimum.

### 15 Highest-Transparency Futures Prop Firms (Fine Print Index)

Ordered deterministically by Fine Print Index disclosure score (16-term audit), verified pages read, and firm slug. Only firms whose pages were all read are listed, so a firm with the same or a higher score can be missing:

| Firm | Plan | Advertised Fee | Activation Fee | Drawdown Type | Consistency Rule | Simulated Pass Cost | Verification Date |
|---|---|---|---|---|---|---|---|
| [Topstep](https://tradinglookup.com/prop-firms/topstep/) | Trading Combine 50K (No Activation Fee path) | $95 | $0 | EOD Trailing | 55% eval / None funded | $246.51 | 2026-12-29 |
| [Tradeify](https://tradinglookup.com/prop-firms/tradeify/) | Growth Gauntlet 50K | $136 | $0 | EOD Trailing | None eval / 40% funded | $396.96 | 2026-12-23 |
| [Blueberry Futures](https://tradinglookup.com/prop-firms/blueberry-futures/) | Accelerated | $184 | $0 | Intraday Trailing | None eval / 20% funded | $494.16 | 2026-12-29 |
| [FuturesElite](https://tradinglookup.com/prop-firms/futures-elite/) | Nitro 50K | $152 | $0 | EOD Trailing | 50% eval / None funded | $434.65 | 2026-12-29 |
| [FunderPro Futures](https://tradinglookup.com/prop-firms/funderpro-futures/) | Beginner | $79 | $0 | EOD Trailing | 40% eval / 50% funded | $209.39 | 2026-12-22 |
| [MyFundedFutures](https://tradinglookup.com/prop-firms/mffu/) | Builder 50K with $1,500 max loss | $125 | $0 | EOD Trailing | None eval / 50% funded | $423.79 | 2026-12-24 |
| [FTMO Futures](https://tradinglookup.com/prop-firms/ftmo-futures/) | Growth 50K | $119 | $0 | EOD Trailing | 40% eval / 40% funded | $332.87 | 2026-12-22 |
| [Winbance](https://tradinglookup.com/prop-firms/winbance/) | Challenge Flex 50K | $239 | Not stated | Intraday Trailing | None eval / 50% funded | $753.79 | 2026-12-24 |
| [Futureify (FXIFY Futures)](https://tradinglookup.com/prop-firms/futureify/) | Flex 50K | $179 | $0 | EOD Trailing | 50% eval / 40% funded | $435.58 | 2026-12-29 |
| [DayTraders.com](https://tradinglookup.com/prop-firms/daytraders/) | Spark 50K (one payout only) | $20 | $5 | EOD Trailing | 50% eval / None funded | $85.10 | 2026-12-24 |
| [Funded Futures Network](https://tradinglookup.com/prop-firms/ffn/) | MAX Standard 50K | $183 | $0 | EOD Trailing | 40% eval / 40% funded | $433.33 | 2026-12-27 |
| [Elite Trader Funding](https://tradinglookup.com/prop-firms/elite/) | 1-Step 50K | $207 | $177 | Intraday Trailing | None stated | $724.55 | 2026-12-29 |
| [E8 Futures](https://tradinglookup.com/prop-firms/e8-futures/) | E8 Signature 50K | $170 | $0 | EOD Trailing | None eval / 35% funded | $482.50 | 2026-12-27 |
| [Phoenix Trader Funding](https://tradinglookup.com/prop-firms/phoenix-trader-funding/) | Classic Growth V3 50K | $128 | $0 | EOD Trailing | 50% eval / None funded | $332.14 | 2026-12-29 |
| [Blue Guardian Futures](https://tradinglookup.com/prop-firms/blue-guardian-futures/) | Reserve 50K | $148.33 | $0 | EOD Trailing | None stated | $391.82 | 2026-12-29 |

### 15 Forex Prop Firms (Most Pages Read)

Ordered by measured rule completeness, then how many of the firm's pages we read, then name. It is not a ranking of the firms:

| Firm | Plan | Advertised Fee | Activation Fee | Drawdown Type | Consistency Rule | Simulated Pass Cost | Verification Date |
|---|---|---|---|---|---|---|---|
| [TopOne Trader](https://tradinglookup.com/prop-firms/forex/top-one-trader/) | Two-Step Pro 100K | $541 | Not stated | Static | None stated | $599.69 | 2026-12-24 |
| [Finotive Funding](https://tradinglookup.com/prop-firms/forex/finotive-funding/) | 2-Step Solo 100K | $325 | Not stated | Static | None stated | $361.67 | 2026-12-24 |
| [Funded7](https://tradinglookup.com/prop-firms/forex/funded7/) | Two Phase 100K | $598.80 | $0 | Static | None stated | $666.67 | 2026-12-24 |
| [FundedElite](https://tradinglookup.com/prop-firms/forex/fundedelite/) | Atom 2-Step 100K | $215 | Not stated | Static | None eval / 50% funded | $240.46 | 2026-12-29 |
| [LegionFunding](https://tradinglookup.com/prop-firms/forex/legionfunding/) | 2-Step 100K | $529 | Not stated | Static | None stated | $587.66 | 2026-12-24 |
| [Pipstone Capital](https://tradinglookup.com/prop-firms/forex/pipstone-capital/) | 2-Step 100K | $599 | $0 | Static | None stated | $633.65 | 2026-12-24 |
| [Funded Academy](https://tradinglookup.com/prop-firms/forex/funded-academy/) | 2 Step Pro Flex | $566.99 | Not stated | Static | None stated | $629.25 | 2026-12-24 |
| [Alpha Capital Group](https://tradinglookup.com/prop-firms/forex/alpha-capital-group/) | Alpha 99 100K | $99 | Not stated | EOD Trailing | None stated | $167.73 | 2026-12-29 |
| [Atmos Funded](https://tradinglookup.com/prop-firms/forex/atmos-funded/) | 2-Step 100K | $549 | $0 | Static | None stated | $610.89 | 2026-12-24 |
| [Fintokei](https://tradinglookup.com/prop-firms/forex/fintokei/) | SwiftTrader 100K | $499 | Not stated | Static | None stated | $989.68 | 2026-12-24 |
| [For Traders](https://tradinglookup.com/prop-firms/forex/for-traders/) | Fast 1-Step 100K | $469 | Not stated | Closed Balance Trailing | None stated | $913.14 | 2026-12-22 |
| [Atlas Funded](https://tradinglookup.com/prop-firms/forex/atlas-funded/) | 2-Step 100K | $443 | Not stated | Static | None stated | $492.12 | 2026-12-24 |
| [Orion Funded](https://tradinglookup.com/prop-firms/forex/orion-funded/) | 2-Step Standard 100K | $629 | $0 | Static | None stated | $921.55 | 2026-12-22 |
| [Falcon Funded](https://tradinglookup.com/prop-firms/forex/falcon-funded/) | Regular 2-Step 100K | $494 | $0 | Static | None eval / 45% funded | $542.33 | 2026-12-29 |
| [FundingRock](https://tradinglookup.com/prop-firms/forex/fundingrock/) | 2-Step 100K | $350 | Not stated | Static | None eval / 30% funded | $533.64 | 2026-12-24 |

### Canonical Deep Hubs

- [Pass Probability Study](https://tradinglookup.com/prop-firms/pass-probability-study/): Simulated pass rates and cost to a first payout, one plan per firm
- [Retail CFD Loss Rates](https://tradinglookup.com/brokers/cfd-loss-rates/): Regulator-mandated UK FCA and EU ESMA retail CFD account loss-rate disclosures (2018-2026)
- [Prop Firm Fine Print Index](https://tradinglookup.com/prop-firms/fine-print-index/): Mechanical 16-term disclosure score and restrictive contract clause audit
- [Payout Proof](https://tradinglookup.com/prop-firms/payout-proof/): Verified payout evidence tiers, printed totals, and on-chain stablecoin payout tracking
- [Payout Rules](https://tradinglookup.com/prop-firms/payout-rules/): Payout splits, minimum withdrawal thresholds, schedules, and consistency caps
- [Pass and Payout Rates](https://tradinglookup.com/prop-firms/pass-and-payout-rates/): Firm-disclosed evaluation pass rates, funded-to-payout ratios, and live funding statistics
- [Prop Firm Closures Register](https://tradinglookup.com/prop-firms/closures-register/): Documented proprietary trading firm closures, suspensions, and counterparty risk history
- [Prop Firm Rule and Fee Changes](https://tradinglookup.com/prop-firms/changes/): Dated before-and-after changelog of prop firm fee, drawdown, and payout rule updates
- [US Futures Prop Firms](https://tradinglookup.com/prop-firms/us-futures/): Verified evaluation fees, activation fees, drawdown rules, and Fine Print Index scores
- [Forex Prop Firms](https://tradinglookup.com/prop-firms/forex/): Forex/CFD prop firm pricing, targets, loss limits, and payout rules
- [Crypto Prop Firms](https://tradinglookup.com/prop-firms/crypto/): Crypto prop firm account plans, drawdown rules, and payout terms
- [State of Prop Firms](https://tradinglookup.com/data/state-of-prop-firms/): Cross-market statistical report on prop firm pricing, rules, pass rates, and payouts
- [State of Retail CFD Losses](https://tradinglookup.com/data/state-of-retail-cfd-losses/): Longitudinal analysis of EU/UK retail CFD investor loss persistence (2018-2026)
- [Prop Firm Price Index (2026-12)](https://tradinglookup.com/data/prop-firm-price-index/2026-12/): Monthly index of non-code evaluation fees and activation charges across futures and forex prop firms
- [Prop Firm Side-by-Side Compare](https://tradinglookup.com/prop-firms/compare/): Head-to-head fee, drawdown, consistency, and rule comparison without paid rankings
- [Trading Journals Compared](https://tradinglookup.com/trading-tools/trading-journals/): Broker compatibility, import methods, pricing, and feature comparison for trade journals

Data only, not financial advice. Verified by TradingLookup.
<!-- TL_RAG_CONSENSUS_END -->

## University Teaching Labs (Jupyter & R)

Turnkey CC BY 4.0 coursework modules with executable Python notebooks, base-R Markdown scripts, 100-point student problem sets, instructor solution keys, bundled CSV snapshots, and BibTeX/RIS/CFF citations are staged under [`teaching-labs/`](teaching-labs/README.md) (see also https://tradinglookup.com/prop-firms/pass-and-payout-rates/ and https://tradinglookup.com/brokers/cfd-loss-rates/).

| Teaching Lab | Discipline | Zenodo DOI | Launch in Google Colab |
|---|---|---|---|
| [Lab 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures (2018-2026, 31 Brokers)](teaching-labs/lab-01-cfd-loss-persistence/README.md) | Empirical Finance / Regulation | [10.5281/zenodo.23735499](https://doi.org/10.5281/zenodo.23735499) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-01-cfd-loss-persistence/lab_01_cfd_loss_persistence.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (Monte Carlo Dataset, Version 1.2.1)](teaching-labs/lab-02-prop-ruin-drawdown/README.md) | Stochastic Simulation / Risk Management | [10.5281/zenodo.24827828](https://doi.org/10.5281/zenodo.24827828) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility](teaching-labs/lab-03-cot-macro-volatility/README.md) | Market Microstructure / Macroeconomics | [10.5281/zenodo.24399946](https://doi.org/10.5281/zenodo.24399946) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-03-cot-macro-volatility/lab_03_cot_macro_volatility.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |

## Programmatic Access and Persistent Identifiers

- **Canonical Data Hub:** https://tradinglookup.com/data/
- **State of Prop Firms Study:** https://tradinglookup.com/prop-firms/pass-and-payout-rates/
- **State of Retail CFD Losses Study:** https://tradinglookup.com/brokers/cfd-loss-rates/
- **Prop Firm Price Index (December 2026):** https://tradinglookup.com/data/prop-firm-price-index/2026-12/
- **Prop Firm Closures Register:** https://tradinglookup.com/prop-firms/closures-register/
- **Global Exchange Market Hours & Holidays:** https://tradinglookup.com/market-hours/ and https://tradinglookup.com/market-hours/holidays/
- **Interactive Calculators:** [True Cost](https://tradinglookup.com/prop-firms/tools/true-cost-calculator/), [Drawdown](https://tradinglookup.com/prop-firms/tools/drawdown-calculator/), [Consistency Rule](https://tradinglookup.com/prop-firms/tools/consistency-rule-calculator/), [Fee Curve](https://tradinglookup.com/trading-tools/fee-curve-calculator/)
- **Read-Only MCP Endpoint (full, 23 tools):** https://tradinglookup.com/mcp
- **Read-Only MCP Endpoint (directory-clean, 20 read-only tools):** https://tradinglookup.com/mcp/directory
- **Public MCP Repository:** https://github.com/tradinglookup/mcp
- **OpenAPI 3.1 Specification:** https://tradinglookup.com/openapi.json
- **Zenodo DOI (CFD Loss-Rate Series):** https://doi.org/10.5281/zenodo.23735499
- **Zenodo Concept DOI (US Futures Prop Ledger):** https://doi.org/10.5281/zenodo.24400023
- **Zenodo Concept DOI (Forex Prop Ledger):** https://doi.org/10.5281/zenodo.24400010
- **Zenodo Concept DOI (Crypto Prop Ledger):** https://doi.org/10.5281/zenodo.24400003
- **Zenodo DOI (Prop Pass Probability Study):** https://doi.org/10.5281/zenodo.24827828
- **Zenodo DOI (Prop Payout Proof Ledger):** https://doi.org/10.5281/zenodo.24827831
- **Zenodo DOI (Prop Fine Print Index):** https://doi.org/10.5281/zenodo.24400009
- **Zenodo DOI (Trading Journals Comparison):** https://doi.org/10.5281/zenodo.24827867
- **Zenodo DOI (Market Hours & Open Calendar):** https://doi.org/10.5281/zenodo.24484299

## Live Minted Zenodo Dataset DOIs (15 Published Bundles)

All permanent Zenodo DOIs below are open for reuse under CC BY 4.0:

| Dataset Bundle | Version DOI | Concept DOI | Version | Canonical Hub |
|---|---|---|---|---|
| 2027 True Cost of Getting Funded (earlier versions: US futures activation fees) | [10.5281/zenodo.25669376](https://doi.org/10.5281/zenodo.25669376) | [10.5281/zenodo.25016955](https://doi.org/10.5281/zenodo.25016955) | `2027.3` | [Canonical page](https://tradinglookup.com/data/) |
| Retail Prop Firm Payout Rules and Consistency Buffers | [10.5281/zenodo.25016959](https://doi.org/10.5281/zenodo.25016959) | [10.5281/zenodo.25016958](https://doi.org/10.5281/zenodo.25016958) | `2026.12` | [Canonical page](https://tradinglookup.com/prop-firms/payout-rules/) |
| Prop Firm Monte Carlo Pass Probability and Ruin Math | [10.5281/zenodo.25669265](https://doi.org/10.5281/zenodo.25669265) | [10.5281/zenodo.25016962](https://doi.org/10.5281/zenodo.25016962) | `1.3.0` | [Canonical page](https://tradinglookup.com/prop-firms/pass-probability-study/) |
| Prop Firm Historical Fee and Rule Changes Ledger | [10.5281/zenodo.25669017](https://doi.org/10.5281/zenodo.25669017) | [10.5281/zenodo.25016964](https://doi.org/10.5281/zenodo.25016964) | `2026.12.2` | [Canonical page](https://tradinglookup.com/prop-firms/changes/) |
| EU/UK CFD Broker Retail Loss Rates (2018-2026) | [10.5281/zenodo.25016974](https://doi.org/10.5281/zenodo.25016974) | [10.5281/zenodo.25016973](https://doi.org/10.5281/zenodo.25016973) | `2026.12` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| UK FCA Crypto Exchange License Register Tracker | [10.5281/zenodo.25016980](https://doi.org/10.5281/zenodo.25016980) | [10.5281/zenodo.25016979](https://doi.org/10.5281/zenodo.25016979) | `2026.12` | [Canonical page](https://tradinglookup.com/crypto-exchanges/uk-licence-tracker/) |
| US State Prediction Market Regulatory Actions (2026) | [10.5281/zenodo.25016982](https://doi.org/10.5281/zenodo.25016982) | [10.5281/zenodo.25016981](https://doi.org/10.5281/zenodo.25016981) | `2026.12` | [Canonical page](https://tradinglookup.com/trading-tools/fee-curve-calculator/) |
| Global Exchange Market Hours and Holiday Schedules | [10.5281/zenodo.25016987](https://doi.org/10.5281/zenodo.25016987) | [10.5281/zenodo.25016986](https://doi.org/10.5281/zenodo.25016986) | `2026.12` | [Canonical page](https://tradinglookup.com/markets/) |
| High-Impact Macro Economic Release Calendar (2026-2027) | [10.5281/zenodo.25016989](https://doi.org/10.5281/zenodo.25016989) | [10.5281/zenodo.25016988](https://doi.org/10.5281/zenodo.25016988) | `2026.12` | [Canonical page](https://tradinglookup.com/economic-calendar/) |
| CFTC COT Retail Positioning Crowd Gauge Series | [10.5281/zenodo.25016991](https://doi.org/10.5281/zenodo.25016991) | [10.5281/zenodo.25016990](https://doi.org/10.5281/zenodo.25016990) | `2026.12` | [Canonical page](https://tradinglookup.com/economic-calendar/) |
| Perps DEX and Prediction Market Fee Curves (2026) | [10.5281/zenodo.25016993](https://doi.org/10.5281/zenodo.25016993) | [10.5281/zenodo.25016992](https://doi.org/10.5281/zenodo.25016992) | `2026.12` | [Canonical page](https://tradinglookup.com/trading-tools/fee-curve-calculator/) |
| Prediction Market Macro-Calibration Panel | [10.5281/zenodo.25169870](https://doi.org/10.5281/zenodo.25169870) | [10.5281/zenodo.25169869](https://doi.org/10.5281/zenodo.25169869) | `1.0.0` | [Canonical page](https://tradinglookup.com/economic-calendar/) |
| Retail vs. Institutional Futures Positioning Divergence Panel (2006-2026) | [10.5281/zenodo.25169883](https://doi.org/10.5281/zenodo.25169883) | [10.5281/zenodo.25169882](https://doi.org/10.5281/zenodo.25169882) | `1.0.0` | [Canonical page](https://tradinglookup.com/market-hours/) |
| Cross-Venue Retail Execution Drag Benchmark | [10.5281/zenodo.25169885](https://doi.org/10.5281/zenodo.25169885) | [10.5281/zenodo.25169884](https://doi.org/10.5281/zenodo.25169884) | `1.0.0` | [Canonical page](https://tradinglookup.com/trading-tools/fee-curve-calculator/) |
| Global Financial Regulatory Enforcement Panel | [10.5281/zenodo.25169887](https://doi.org/10.5281/zenodo.25169887) | [10.5281/zenodo.25169886](https://doi.org/10.5281/zenodo.25169886) | `2026.12.0` | [Canonical page](https://tradinglookup.com/crypto-exchanges/uk-licence-tracker/) |

## Verify Integrity Locally

```bash
node -e "const fs=require('fs'),c=require('crypto'),m=JSON.parse(fs.readFileSync('checksums.json','utf8'));for(const f of m.files){const h=c.createHash('sha256').update(fs.readFileSync(f.file)).digest('hex');if(h===f.sha256){continue;}throw new Error('Mismatch: '+f.file);}console.log('Verified',m.files.length,'files');"
```

## Citation

Use `CITATION.cff` or link directly to the canonical study pages on https://tradinglookup.com/data/ when referencing these tables in papers, journalism, or open-source models:

```bibtex
@dataset{tradinglookup_open_datasets_2026,
  author    = {Burnett, Alexander and Stones, Sydney},
  title     = {{TradingLookup Open Financial Datasets}},
  year      = {2026},
  version   = {2026.12.10},
  publisher = {TradingLookup / Zenodo},
  doi       = {10.5281/zenodo.23735499},
  license   = {CC-BY-4.0},
  url       = "https://tradinglookup.com/data/"
}
```

## Risk Notice and Disclaimer

> CFDs are complex instruments and come with a high risk of losing money rapidly due to leverage.

Attribution: TradingLookup (independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones). Data only, not financial advice. Verified by TradingLookup.
