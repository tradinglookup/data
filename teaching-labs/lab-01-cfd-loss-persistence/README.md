# Lab 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures (2018-2026, 31 Brokers)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-01-cfd-loss-persistence/lab_01_cfd_loss_persistence.ipynb)

- **Discipline:** Empirical Finance / Financial Regulation / Behavioral Finance
- **Recommended Level:** Advanced Undergraduate or Master's (MSc Finance, Quantitative Economics, Financial Regulation)
- **Estimated Class Time:** 90 to 120 minutes (or 1-week graded problem set)
- **Canonical Reference Pages:** [TradingLookup CFD Loss Rates](https://tradinglookup.com/brokers/cfd-loss-rates/) | [TradingLookup Open Data Hub](https://tradinglookup.com/data/) | [Academic Citations](https://tradinglookup.com/academic-citations/)
- **Verified Zenodo DOIs:** [`10.5281/zenodo.23735499`](https://doi.org/10.5281/zenodo.23735499) (`brokers-cfd-loss-rates`) | [`10.5281/zenodo.24400045`](https://doi.org/10.5281/zenodo.24400045) (`state-of-retail-cfd-losses`)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))

## Module Summary

Following the European Securities and Markets Authority (ESMA) 2018 product intervention measures and the UK Financial Conduct Authority (FCA) COBS 22.5 rules, regulated retail CFD brokers must display the trailing 12-month share of retail accounts losing money, updated quarterly. This turnkey lab equips students with 31 live broker disclosures (read from the UK in October 2026) and 404 archived quarterly observations across 18 brokers (2018-Q3 through 2026-Q4) to test whether mandatory leverage caps and risk warnings eliminated persistent retail losses.

## Measured Headline Results (Verified From Bundled CSVs)

- **Live Cross-Section (`data/cfd-loss-rates-live.csv`, n = 31):** Median 73.46%, mean 70.40%, standard deviation 7.27 percentage points (pp), IQR 10.00 pp (Q1 65.00% to Q3 75.00%), range 51.00% (eToro, entity unconfirmed) to 84.00% (Libertex, CySEC).
- **Regulatory Comparison:** FCA-regulated entities (n = 22) have a median of 71.80% (mean 70.41%, SD 6.05 pp); EU-regulated entities (CySEC + BaFin, n = 7) have a median of 74.00% (mean 73.92%, SD 7.36 pp). Welch two-sample test yields a difference of +3.52 pp (`t = 1.147`, `df = 8.75`), showing no statistically significant regulatory arbitrage at the 5% level.
- **Historical Panel (`data/cfd-loss-rates-history.csv`, 404 rows, 18 brokers, 2018-Q3 to 2026-Q4):** After excluding 5 brokers with documented data-hygiene caveats (`eToro`, `Spreadex`, `AvaTrade`, `Trading 212`, `FxPro`), the 13-broker unflagged panel (n = 303 broker-quarters) exhibits a broker fixed-effects time slope of -0.2145 pp/quarter (-0.858 pp/year, `t = -9.29`, within-`R^2 = 0.2298`).
- **Persistence and Variance Decomposition:** Across 273 consecutive broker-quarter pairs (13 unflagged brokers), quarterly AR(1) persistence is `phi = 0.8790` (`t = 29.54`, `R^2 = 0.7630`), implying a stationary long-run mean of 71.15%. Between-broker differences explain 44.63% of total panel variance in the clean panel (52.37% across all 18 brokers).

## Included Files

| File | Purpose |
|---|---|
| `lab_01_cfd_loss_persistence.ipynb` | Executable Python notebook (pure Python stdlib local fallback + optional Colab `pandas`/`matplotlib` plots) |
| `lab_01_cfd_loss_persistence.Rmd` | Base-R Markdown script requiring zero external packages |
| `problem-set.md` | Five-part 100-point graded student assignment |
| `instructor-solution-key.md` | Complete worked answers, exact empirical values, and grading rubric |
| `data/cfd-loss-rates-live.csv` | Live snapshot of 31 CFD providers with source URLs, warning text, and verification notes |
| `data/cfd-loss-rates-history.csv` | 404 archived quarterly Wayback Machine disclosures (2018-Q3 to 2026-Q4) |
| `data/LICENSE-CC-BY-4.0.txt` | CC BY 4.0 license and scope attribution notice |
| `CITATION.cff` and `citations/` | CFF, BibTeX, RIS, and APA citation records |

## How to Run

- **Google Colab (1-click):** Click the badge above (synced to the public [`tradinglookup/data`](https://github.com/tradinglookup/data) mirror on release). Cell 1 loads local CSVs if present or fetches the exact snapshot from `tradinglookup/data`.
- **Local Python:** Run inside this folder with standard Python 3 (no third-party packages required).
- **RStudio / Posit Cloud:** Open `lab_01_cfd_loss_persistence.Rmd` and knit to HTML using base R.
