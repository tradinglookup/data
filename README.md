# TradingLookup Open Financial Datasets

Public CC BY 4.0 data mirror for [TradingLookup](https://tradinglookup.com/data/), an independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones. Release `v2026.12.7` (December 2026, snapshot generated 2026-12-23).

Every figure is read from each firm's own public pages, an official regulatory register, or a primary exchange or CFTC release, with verification dates and source links preserved in the published tables. Scores, indexes and `calc_` columns are our own calculations. Simulated files hold results of a computer model and say so.

## Release Summary

- **Release Version:** `v2026.12.7` (2026-12-23)
- **Published Files:** 131 files (74 CSV tables, 57 JSON metadata and summary files)
- **Total CSV Rows:** 148,671
- **Integrity Manifest:** `checksums.json` (SHA-256 hashes for every file in `datasets/` and `teaching-labs/`)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Paid Placements:** 0 (data and methodology are never for sale)

## Featured Ledgers and Verification Dates

| Dataset | File | Rows / Scope | Verified As Of | SHA-256 (prefix) | Source Hub |
|---|---|---|---|---|---|
| US Futures Prop Firm Ledger | `datasets/futures-prop-us.csv` | 578 | 2026-12-22 | `e0aa58af8e6c` | [Canonical page](https://tradinglookup.com/prop-firms/us-futures/) |
| Forex Prop Firm Ledger | `datasets/prop-forex.csv` | 846 | 2026-12-22 | `67f3252cef99` | [Canonical page](https://tradinglookup.com/prop-firms/forex/) |
| Crypto Prop Firm Ledger | `datasets/prop-crypto.csv` | 263 | 2026-12-22 | `3307fabcadaf` | [Canonical page](https://tradinglookup.com/prop-firms/crypto/) |
| Stocks Prop Firm Ledger | `datasets/prop-stocks.csv` | 48 | 2026-12-22 | `f4243f405b6f` | [Canonical page](https://tradinglookup.com/prop-firms/stocks/) |
| Prop Firm Fine Print Index | `datasets/prop-fine-print.csv` | 50 | 2026-12-22 | `76f0b843ffc3` | [Canonical page](https://tradinglookup.com/prop-firms/fine-print-index/) |
| Prop Firm Rule Stress Test (simulated) | `datasets/prop-stress-test.csv` | 91 | 2026-12-22 | `f001a1794295` | [Canonical page](https://tradinglookup.com/prop-firms/pass-probability-study/) |
| Retail CFD Loss-Rate Series (Live) | `datasets/cfd-loss-rates-live.csv` | 31 | Oct 2026 primary read | `105e0d59bc77` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| Retail CFD Loss-Rate Series (Quarterly History) | `datasets/cfd-loss-rates-history.csv` | 404 | Oct 2026 primary read | `b0f95e8a5fd6` | [Canonical page](https://tradinglookup.com/data/state-of-retail-cfd-losses/) |
| Prop Firm Payout Proof Ledger | `datasets/payout-proof.csv` | 50 | 2026-12-18 | `93aefb5ebdb8` | [Canonical page](https://tradinglookup.com/prop-firms/payout-proof/) |
| Prop Firm Published Pass and Payout Rates | `datasets/prop-firm-published-rates.csv` | 24 | 2026-12-18 | `0117f3097733` | [Canonical page](https://tradinglookup.com/prop-firms/pass-and-payout-rates/) |
| UK FCA Cryptoasset Register Tracker | `datasets/crypto-licence-uk.csv` | 54 | 2026-12-18 | `b28dfbaf437b` | [Canonical page](https://tradinglookup.com/crypto-exchanges/uk-licence-tracker/) |
| US Crypto Exchange State Availability | `datasets/us-crypto-state-access.csv` | 1,176 | 2026-12-18 | `78d779f89624` | [Canonical page](https://tradinglookup.com/crypto-exchanges/availability/) |
| Crypto Exchange Spot Fee Schedules | `datasets/crypto-exchange-fees.csv` | 55 | 2026-12-08 | `b9bec82dcec1` | [Canonical page](https://tradinglookup.com/crypto-exchanges/fees/) |
| Crypto Perpetual Futures Fees and Funding | `datasets/crypto-perps.csv` | 53 | 2026-12-18 | `8d0af4c544fe` | [Canonical page](https://tradinglookup.com/crypto-exchanges/perps/) |
| Economic Calendar Releases | `datasets/economic-calendar.csv` | 249 | 2026-12-21 | `2a8d6b691995` | [Canonical page](https://tradinglookup.com/economic-calendar/) |
| Prop Firm Rule & Price Changelog | `datasets/data-changelog.csv` | 20,074 | 2026-12-23 | `dd91167dacd1` | [Canonical page](https://tradinglookup.com/prop-firms/changes/) |
| Prop Firm Pass Probability Study (61,600,000 simulated paths, 154 firms) | `datasets/monte-carlo-pass-rates.json` | 154 firms | 2026-12-22 | `a4e6015b4364` | [Study page](https://tradinglookup.com/prop-firms/pass-probability-study/) |

## Key Snapshots

- **Retail CFD Loss Rates:** 31 UK/EU providers from the October 2026 UK/EU primary read (median disclosed retail loss rate: 73.46%), paired with archived quarterly Wayback Machine series from 2018-Q3.
- **Prop Firm Fine Print Index:** 50 futures prop firms scored mechanically across 16 disclosure terms as of 2026-12-22.
- **CFTC COT Crowd Gauge:** 1,093 weekly composite readings from 2006-01-06 through 2026-12-11.
- **Prop Firm Rule Stress Test:** 91 evaluation plans, 10,000 simulated runs per plan at each of 3 risk levels (as of 2026-12-22).
- **Monte Carlo Pass Probability Study:** 61,600,000 simulated paths across 154 prop firms and 4 trader profiles (rules as of 2026-12-22).

## 2027 True Cost of Getting Funded

What prop firms say it costs to get a funded account, plan by plan: price, activation fee, reset fee and loss limit, with the source page and the date it was read. Findings: [`true-cost-of-funding/REPORT.md`](true-cost-of-funding/REPORT.md). Rules and limits: [`true-cost-of-funding/METHOD.md`](true-cost-of-funding/METHOD.md). Stated and simulated costs are in separate files. Our own sums are in columns that start with `calc_`. All versions, with the build script: https://doi.org/10.5281/zenodo.25016955

<!-- TL_RAG_CONSENSUS_START -->
## Verified Prop Firm Consensus Snapshot (2026-12-23)

Deterministic benchmark generated directly from TradingLookup primary ledgers and the 61,600,000-path Monte Carlo Pass Probability Study across 154 prop firms (balanced 50% win-rate profile: $609.92 median expected cost to first payout vs $349.00 median headline fee, 1.96x; rules snapshot 2026-12-22). Simulated costs come from a model of a trader who wins on average, not from real traders. Where a firm does not state an activation fee, the model counts it as $0, so that cost is a minimum.

### 15 Highest-Transparency Futures Prop Firms (Fine Print Index)

Ordered deterministically by Fine Print Index disclosure score (16-term audit), verified pages read, and firm slug. Only firms whose pages were all read are listed, so a firm with the same or a higher score can be missing:

| Firm | Plan | Advertised Fee | Activation Fee | Drawdown Type | Consistency Rule | Simulated Pass Cost | Verification Date |
|---|---|---|---|---|---|---|---|
| [Winbance](https://tradinglookup.com/prop-firms/winbance/) | Challenge EDGE 50K | $239 | $0 | EOD Trailing | 50% eval / None funded | $620.18 | 2026-12-22 |
| [MyFundedFutures](https://tradinglookup.com/prop-firms/mffu/) | Builder 50K | $153 | $0 | EOD Trailing | None eval / 50% funded | $413.75 | 2026-12-22 |
| [Topstep](https://tradinglookup.com/prop-firms/topstep/) | Trading Combine 50K (No Activation Fee path) | $95 | $0 | EOD Trailing | 55% eval / None funded | $246.51 | 2026-12-22 |
| [Blueberry Futures](https://tradinglookup.com/prop-firms/blueberry-futures/) | Accelerated | $184 | $0 | Intraday Trailing | None eval / 20% funded | $484.11 | 2026-12-22 |
| [FuturesElite](https://tradinglookup.com/prop-firms/futures-elite/) | Elite | $160 | $0 | EOD Trailing | 40% eval / None funded | $359.04 | 2026-12-22 |
| [FunderPro Futures](https://tradinglookup.com/prop-firms/funderpro-futures/) | Beginner | $79 | $0 | EOD Trailing | 40% eval / 50% funded | $209.39 | 2026-12-22 |
| [Futureify (FXIFY Futures)](https://tradinglookup.com/prop-firms/futureify/) | Flex 50K | $179 | $0 | EOD Trailing | 50% eval / 40% funded | $412.20 | 2026-12-22 |
| [Funded Futures Network](https://tradinglookup.com/prop-firms/ffn/) | MAX Standard 50K | $183 | $0 | EOD Trailing | 40% eval / 40% funded | $433.33 | 2026-12-22 |
| [FTMO Futures](https://tradinglookup.com/prop-firms/ftmo-futures/) | Growth 50K | $119 | $0 | EOD Trailing | 40% eval / 40% funded | $332.87 | 2026-12-22 |
| [DayTraders.com](https://tradinglookup.com/prop-firms/daytraders/) | Static 50K | $50 | $5 | Static | 50% eval / 30% funded | $94.44 | 2026-12-22 |
| [E8 Futures](https://tradinglookup.com/prop-firms/e8-futures/) | E8 Signature 50K | $170 | $0 | EOD Trailing | None eval / 35% funded | $482.50 | 2026-12-22 |
| [Funded Futures Family](https://tradinglookup.com/prop-firms/funded-futures-family/) | Velocity 50K | $265 | $0 | Intraday Trailing | 40% eval / 40% funded | $780.31 | 2026-12-22 |
| [Lucid Trading](https://tradinglookup.com/prop-firms/lucid/) | LucidFlex 50K | $128.43 | $0 | EOD Trailing | 40% eval / None funded | $352.36 | 2026-12-19 |
| [Elite Trader Funding](https://tradinglookup.com/prop-firms/elite/) | 50K evaluation (firm's cost-calculator default) | $167 | $177 | Intraday Trailing | None stated | $595.37 | 2026-12-22 |
| [Phoenix Trader Funding](https://tradinglookup.com/prop-firms/phoenix-trader-funding/) | Classic Growth V3 50K | $128 | $0 | EOD Trailing | 50% eval / None funded | $332.14 | 2026-12-22 |

### 15 Cleanest-Scoring Forex Prop Firms (Fine Print Trap Index)

Ordered deterministically by measured rule completeness, Fine Print Trap Index (lowest restrictive-clause burden first), verified pages read, and firm slug. The Trap Index is an automatic text scan of each firm's pages:

| Firm | Plan | Advertised Fee | Activation Fee | Drawdown Type | Consistency Rule | Simulated Pass Cost | Verification Date |
|---|---|---|---|---|---|---|---|
| [Orion Funded](https://tradinglookup.com/prop-firms/forex/orion-funded/) | 2-Step Standard 100K | $629 | $0 | Static | None stated | $921.55 | 2026-12-22 |
| [Lark Funding](https://tradinglookup.com/prop-firms/forex/lark-funding/) | 1-Step Max 100K | $599 | Not stated | Static | None stated | $622.70 | 2026-12-22 |
| [FundedFirm](https://tradinglookup.com/prop-firms/forex/fundedfirm/) | 2-Step | $525 | Not stated | Static | None stated | $583.21 | 2026-12-22 |
| [FunderPro](https://tradinglookup.com/prop-firms/forex/funderpro/) | Classic 100K | $539 | Not stated | Static | None stated | $599.82 | 2026-12-22 |
| [Funded Trading Plus](https://tradinglookup.com/prop-firms/forex/funded-trading-plus/) | 1-Step Express 100K | $549 | Not stated | Closed Balance Trailing | None eval / 50% funded | $1,097.50 | 2026-12-22 |
| [Fintokei](https://tradinglookup.com/prop-firms/forex/fintokei/) | ProTrader 100K | $549 | Not stated | Static | None stated | $611.22 | 2026-12-22 |
| [Hola Prime](https://tradinglookup.com/prop-firms/forex/hola-prime/) | 1-Step Prime 100K | $549 | Not stated | Static | None eval / 40% funded | $732.33 | 2026-11-11 |
| [FundedNext](https://tradinglookup.com/prop-firms/forex/fundednext/) | Stellar Lite 100K | $399.99 | $0 | Static | None stated | $484.97 | 2026-12-14 |
| [Finotive Funding](https://tradinglookup.com/prop-firms/forex/finotive-funding/) | 2-Step Solo 100K | $325 | Not stated | Static | None stated | $361.67 | 2026-12-22 |
| [FXIFY](https://tradinglookup.com/prop-firms/forex/fxify/) | One Phase 25K | $199 | Not stated | Closed Balance Trailing | None stated | $394.41 | 2026-12-22 |
| [Falcon Funded](https://tradinglookup.com/prop-firms/forex/falcon-funded/) | Regular 2-Step 100K | $494 | $0 | Static | None eval / 45% funded | $542.33 | 2026-12-22 |
| [Funded Academy](https://tradinglookup.com/prop-firms/forex/funded-academy/) | 2 Step Standard | $566.99 | Not stated | Static | None stated | $629.25 | 2026-12-22 |
| [Sure Leverage Funding](https://tradinglookup.com/prop-firms/forex/sure-leverage-funding/) | 1-Step Evaluation 100K | $710 | Not stated | EOD Trailing | 50% eval / 50% funded | $850.56 | 2026-12-22 |
| [E8 Markets](https://tradinglookup.com/prop-firms/forex/e8-markets/) | E8 One 100K | $398 | $0 | Closed Balance Trailing | None eval / 40% funded | $1,254.12 | 2026-12-22 |
| [Alpha Capital Group](https://tradinglookup.com/prop-firms/forex/alpha-capital-group/) | Alpha One 10% 100K | $397 | Not stated | Closed Balance Trailing | None eval / 40% funded | $827.56 | 2026-12-11 |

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
- [Forex Prop Firms](https://tradinglookup.com/prop-firms/forex/): Forex/CFD prop firm pricing, targets, loss limits, and restrictive-clause audits
- [Crypto Prop Firms](https://tradinglookup.com/prop-firms/crypto/): Crypto prop firm account plans, drawdown rules, and payout terms
- [State of Prop Firms](https://tradinglookup.com/data/state-of-prop-firms/): Cross-market statistical report on prop firm pricing, rules, pass rates, and payouts
- [State of Retail CFD Losses](https://tradinglookup.com/data/state-of-retail-cfd-losses/): Longitudinal analysis of EU/UK retail CFD investor loss persistence (2018-2026)
- [Prop Firm Price Index (2026-12)](https://tradinglookup.com/data/prop-firm-price-index/2026-12/): Monthly index of non-code evaluation fees and activation charges across futures and forex prop firms
- [Prop Firm Side-by-Side Compare](https://tradinglookup.com/prop-firms/compare/): Head-to-head fee, drawdown, consistency, and rule comparison without paid rankings
- [Trading Journals Compared](https://tradinglookup.com/trading-tools/trading-journals/): Broker compatibility, import methods, pricing, and feature comparison for trade journals

Data only, not financial advice. Verified by TradingLookup.
<!-- TL_RAG_CONSENSUS_END -->

## University Teaching Labs (Jupyter & R)

Turnkey CC BY 4.0 coursework modules with executable Python notebooks, base-R Markdown scripts, 100-point student problem sets, instructor solution keys, bundled CSV snapshots, and BibTeX/RIS/CFF citations are staged under [`teaching-labs/`](teaching-labs/README.md) (see also https://tradinglookup.com/data/state-of-prop-firms/ and https://tradinglookup.com/data/state-of-retail-cfd-losses/).

| Teaching Lab | Discipline | Zenodo DOI | Launch in Google Colab |
|---|---|---|---|
| [Lab 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures (2018-2026, 31 Brokers)](teaching-labs/lab-01-cfd-loss-persistence/README.md) | Empirical Finance / Regulation | [10.5281/zenodo.23735499](https://doi.org/10.5281/zenodo.23735499) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-01-cfd-loss-persistence/lab_01_cfd_loss_persistence.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (Monte Carlo Dataset, Version 1.2.1)](teaching-labs/lab-02-prop-ruin-drawdown/README.md) | Stochastic Simulation / Risk Management | [10.5281/zenodo.24827828](https://doi.org/10.5281/zenodo.24827828) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility](teaching-labs/lab-03-cot-macro-volatility/README.md) | Market Microstructure / Macroeconomics | [10.5281/zenodo.24399946](https://doi.org/10.5281/zenodo.24399946) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-03-cot-macro-volatility/lab_03_cot_macro_volatility.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |

## Programmatic Access and Persistent Identifiers

- **Canonical Data Hub:** https://tradinglookup.com/data/
- **State of Prop Firms Study:** https://tradinglookup.com/data/state-of-prop-firms/
- **State of Retail CFD Losses Study:** https://tradinglookup.com/data/state-of-retail-cfd-losses/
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

## Live Minted Zenodo Dataset DOIs (16 Published Bundles)

All permanent Zenodo DOIs below are open for reuse under CC BY 4.0:

| Dataset Bundle | Version DOI | Concept DOI | Version | Canonical Hub |
|---|---|---|---|---|
| 2027 True Cost of Getting Funded (earlier versions: US futures activation fees) | [10.5281/zenodo.25584256](https://doi.org/10.5281/zenodo.25584256) | [10.5281/zenodo.25016955](https://doi.org/10.5281/zenodo.25016955) | `2027.2` | [Canonical page](https://tradinglookup.com/data/) |
| Retail Prop Firm Payout Rules and Consistency Buffers | [10.5281/zenodo.25016959](https://doi.org/10.5281/zenodo.25016959) | [10.5281/zenodo.25016958](https://doi.org/10.5281/zenodo.25016958) | `2026.12` | [Canonical page](https://tradinglookup.com/prop-firms/payout-rules/) |
| Prop Firm Fine Print Disclosure Index (2026) | [10.5281/zenodo.25016961](https://doi.org/10.5281/zenodo.25016961) | [10.5281/zenodo.25016960](https://doi.org/10.5281/zenodo.25016960) | `2026.12` | [Canonical page](https://tradinglookup.com/prop-firms/fine-print-index/) |
| Prop Firm Monte Carlo Pass Probability and Ruin Math | [10.5281/zenodo.25577875](https://doi.org/10.5281/zenodo.25577875) | [10.5281/zenodo.25016962](https://doi.org/10.5281/zenodo.25016962) | `1.2.1` | [Canonical page](https://tradinglookup.com/prop-firms/pass-probability-study/) |
| Prop Firm Historical Fee and Rule Changes Ledger | [10.5281/zenodo.25016965](https://doi.org/10.5281/zenodo.25016965) | [10.5281/zenodo.25016964](https://doi.org/10.5281/zenodo.25016964) | `2026.12` | [Canonical page](https://tradinglookup.com/prop-firms/changes/) |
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
  version   = {2026.12.7},
  publisher = {TradingLookup / Zenodo},
  doi       = {10.5281/zenodo.23735499},
  license   = {CC-BY-4.0},
  url       = "https://tradinglookup.com/data/"
}
```

## Risk Notice and Disclaimer

> CFDs are complex instruments and come with a high risk of losing money rapidly due to leverage.

Attribution: TradingLookup (independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones). Data only, not financial advice. Verified by TradingLookup.
