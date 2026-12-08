# TradingLookup Open Financial Datasets

Public CC BY 4.0 data mirror for [TradingLookup](https://tradinglookup.com/data/), an independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones. Release `v2026.12.1` (December 2026, snapshot generated 2026-12-08).

Every figure is read from each firm's own public pages, an official regulatory register, or a primary exchange or CFTC release, with verification dates and source links preserved in the published tables.

## Release Summary

- **Release Version:** `v2026.12.1` (2026-12-08)
- **Published Files:** 124 files (71 CSV tables, 53 JSON metadata and summary files)
- **Total CSV Rows:** 136,668
- **Integrity Manifest:** `checksums.json` (SHA-256 hashes for every staged dataset file)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Paid Placements:** 0 (data and methodology are never for sale)

## Featured Ledgers and Verification Dates

| Dataset | File | Rows / Scope | Verified As Of | SHA-256 (prefix) | Source Hub |
|---|---|---|---|---|---|
| US Futures Prop Firm Ledger | `datasets/futures-prop-us.csv` | 208 | 2026-12-08 | `cc328d3c9571` | [Canonical page](https://tradinglookup.com/prop-firms/us-futures/) |
| Forex Prop Firm Ledger | `datasets/prop-forex.csv` | 412 | 2026-12-08 | `297615cf4f35` | [Canonical page](https://tradinglookup.com/prop-firms/forex/) |
| Crypto Prop Firm Ledger | `datasets/prop-crypto.csv` | 209 | 2026-12-01 | `2dbd85b479c8` | [Canonical page](https://tradinglookup.com/prop-firms/crypto/) |
| Stocks Prop Firm Ledger | `datasets/prop-stocks.csv` | 51 | 2026-12-07 | `b492e6919d2c` | [Canonical page](https://tradinglookup.com/prop-firms/stocks/) |
| Prop Firm Fine Print Index | `datasets/prop-fine-print.csv` | 50 | 2026-12-08 | `77ddeb3cd459` | [Canonical page](https://tradinglookup.com/prop-firms/fine-print-index/) |
| Prop Firm Rule Stress Test | `datasets/prop-stress-test.csv` | 63 | 2026-12-08 | `d2d267caafde` | [Canonical page](https://tradinglookup.com/prop-firms/pass-probability-study/) |
| Retail CFD Loss-Rate Series (Live) | `datasets/cfd-loss-rates-live.csv` | 31 | 2026-10-06 | `105e0d59bc77` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| Retail CFD Loss-Rate Series (Quarterly History) | `datasets/cfd-loss-rates-history.csv` | 404 | 2026-10-06 | `b0f95e8a5fd6` | [Canonical page](https://tradinglookup.com/brokers/cfd-loss-rates/) |
| CFTC COT Crowd Gauge History | `datasets/crowd-gauge-history.csv` | 21,330 | 2026-12-04 | `a79d0dd8d8c4` | [Canonical page](https://tradinglookup.com/data/crowd-gauge/) |
| UK FCA Cryptoasset Register Tracker | `datasets/crypto-licence-uk.csv` | 54 | 2026-11-25 | `fb2cacadb626` | [Canonical page](https://tradinglookup.com/crypto-exchanges/uk-licence-tracker/) |
| Prop Firm Rule & Price Changelog | `datasets/data-changelog.csv` | 9,914 | 2026-12-08 | `920fba6d536a` | [Canonical page](https://tradinglookup.com/prop-firms/changes/) |
| Prop Firm Pass Probability Study (44,400,000 paths, 148 firms) | `datasets/monte-carlo-pass-rates.json` | 148 firms | 2026-11-25 | `8697e5aa84f7` | [Study page](https://tradinglookup.com/prop-firms/pass-probability-study/) |

## Key Measured Snapshots

- **Retail CFD Loss Rates:** 31 UK/EU providers read as of 2026-10-06 (median disclosed retail loss rate: 73.46%), paired with archived quarterly Wayback Machine series from 2018-Q3.
- **Prop Firm Fine Print Index:** 50 futures prop firms scored mechanically across 16 disclosure terms as of 2026-12-08.
- **CFTC COT Crowd Gauge:** 1,092 weekly composite readings from 2006-01-06 through 2026-12-04.
- **Prop Firm Rule Stress Test:** 63 evaluation plans tested at 10,000 runs per plan across 3 risk levels (as of 2026-12-08).
- **Monte Carlo Pass Probability Study:** 44,400,000 simulated paths across 148 prop firms and 3 trader profiles (rules as of 2026-11-25).

## University Teaching Labs (Jupyter & R)

Turnkey CC BY 4.0 coursework modules with executable Python notebooks, base-R Markdown scripts, 100-point student problem sets, instructor solution keys, bundled CSV snapshots, and BibTeX/RIS/CFF citations are staged under [`teaching-labs/`](teaching-labs/README.md) (see also https://tradinglookup.com/for-universities/).

| Teaching Lab | Discipline | Zenodo DOI | Launch in Google Colab |
|---|---|---|---|
| [Lab 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures (2018-2026, 31 Brokers)](teaching-labs/lab-01-cfd-loss-persistence/README.md) | Empirical Finance / Regulation | [10.5281/zenodo.23735499](https://doi.org/10.5281/zenodo.23735499) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-01-cfd-loss-persistence/lab_01_cfd_loss_persistence.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (44.4M-Path Monte Carlo Dataset)](teaching-labs/lab-02-prop-ruin-drawdown/README.md) | Stochastic Simulation / Risk Management | [10.5281/zenodo.24400039](https://doi.org/10.5281/zenodo.24400039) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |
| [Lab 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility](teaching-labs/lab-03-cot-macro-volatility/README.md) | Market Microstructure / Macroeconomics | [10.5281/zenodo.24399946](https://doi.org/10.5281/zenodo.24399946) | <a href="https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-03-cot-macro-volatility/lab_03_cot_macro_volatility.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a> |

## Programmatic Access and Persistent Identifiers

- **Canonical Data Hub:** https://tradinglookup.com/data/
- **Read-Only MCP Endpoint (full):** https://tradinglookup.com/mcp
- **Read-Only MCP Endpoint (directory-clean):** https://tradinglookup.com/mcp/directory
- **OpenAPI 3.1 Specification:** https://tradinglookup.com/openapi.json
- **Zero-JS SVG Embed Kit:** https://tradinglookup.com/embed-kit/
- **Academic Citations (BibTeX and RIS):** https://tradinglookup.com/academic-citations/
- **Zenodo DOI (CFD Loss-Rate Series):** https://doi.org/10.5281/zenodo.23735499
- **Zenodo Concept DOI (US Futures Prop Ledger):** https://doi.org/10.5281/zenodo.24400023
- **Zenodo Concept DOI (Forex Prop Ledger):** https://doi.org/10.5281/zenodo.24400010
- **Zenodo Concept DOI (Crypto Prop Ledger):** https://doi.org/10.5281/zenodo.24400003
- **Harvard Dataverse Collection DOI:** https://doi.org/10.7910/DVN/MN9PYC

## Verify Integrity Locally

```bash
node -e "const fs=require('fs'),c=require('crypto'),m=JSON.parse(fs.readFileSync('checksums.json','utf8'));for(const f of m.files){const h=c.createHash('sha256').update(fs.readFileSync(f.file)).digest('hex');if(h===f.sha256){continue;}throw new Error('Mismatch: '+f.file);}console.log('Verified',m.files.length,'files');"
```

## Citation

Use `CITATION.cff` or the citation formats on https://tradinglookup.com/academic-citations/ when referencing these tables in papers, journalism, or open-source models:

```bibtex
@dataset{tradinglookup_open_datasets_2026,
  author    = {Burnett, Alexander and Stones, Sydney},
  title     = {{TradingLookup Open Financial Datasets}},
  year      = {2026},
  version   = {2026.12.1},
  publisher = {TradingLookup / Zenodo},
  doi       = {10.5281/zenodo.23735499},
  license   = {CC-BY-4.0},
  url       = {https://tradinglookup.com/data/}
}
```

## Risk Notice and Disclaimer

> CFDs are complex instruments and come with a high risk of losing money rapidly due to leverage.

Attribution: TradingLookup (independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones). Data only, not financial advice. Verified by TradingLookup.
