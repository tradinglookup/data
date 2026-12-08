# TradingLookup Open-Data University Teaching Labs

Turnkey, zero-paywall empirical finance, quantitative risk management, and market microstructure coursework modules built on verified, dated CC BY 4.0 datasets archived on Zenodo. Every lab ships with an executable Python notebook (1-click Google Colab + offline pure-Python stdlib execution), a base-R Markdown script, a 100-point student problem set, a complete instructor solution key, bundled CC BY 4.0 CSV snapshots, and machine-readable citations (`CITATION.cff`, BibTeX, RIS, APA).

- **University Resource Hub:** [https://tradinglookup.com/for-universities/](https://tradinglookup.com/for-universities/)
- **Open Data Hub:** [https://tradinglookup.com/data/](https://tradinglookup.com/data/)
- **Academic Citations & DOIs:** [https://tradinglookup.com/academic-citations/](https://tradinglookup.com/academic-citations/)
- **Public GitHub Data Mirror:** [https://github.com/tradinglookup/data](https://github.com/tradinglookup/data)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) — free for syllabus adoption, LMS uploads (Canvas, Blackboard, Moodle), classroom handouts, and student capstone research with attribution.

---

## Coursework Module Index

| Module | Discipline | Verified Zenodo DOI(s) | Bundled Snapshot(s) | Launch in Google Colab |
|---|---|---|---|---|
| [Lab 01: Retail Investor Loss Persistence Under Mandatory ESMA/FCA Disclosures (2018-2026, 31 Brokers)](lab-01-cfd-loss-persistence/README.md) | Empirical Finance / Regulation | [`10.5281/zenodo.23735499`](https://doi.org/10.5281/zenodo.23735499), [`10.5281/zenodo.24400045`](https://doi.org/10.5281/zenodo.24400045) | 31 live brokers + 404 quarterly disclosures (2018-Q3 to 2026-Q4) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-01-cfd-loss-persistence/lab_01_cfd_loss_persistence.ipynb) |
| [Lab 02: Path-Dependent Ruin and Trailing Drawdown Math in Retail Proprietary Trading (44.4M-Path Monte Carlo Dataset)](lab-02-prop-ruin-drawdown/README.md) | Stochastic Simulation / Risk Management | [`10.5281/zenodo.24400039`](https://doi.org/10.5281/zenodo.24400039), [`10.5281/zenodo.24400015`](https://doi.org/10.5281/zenodo.24400015), [`10.5281/zenodo.24400002`](https://doi.org/10.5281/zenodo.24400002) | 148 firm plans across 4 markets (44,400,000 simulated paths) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-02-prop-ruin-drawdown/lab_02_prop_ruin_drawdown.ipynb) |
| [Lab 03: CFTC Commitments of Traders Positioning and Central Bank Release Volatility](lab-03-cot-macro-volatility/README.md) | Market Microstructure / Macroeconomics | [`10.5281/zenodo.24399946`](https://doi.org/10.5281/zenodo.24399946), [`10.5281/zenodo.24399971`](https://doi.org/10.5281/zenodo.24399971), [`10.5281/zenodo.24399975`](https://doi.org/10.5281/zenodo.24399975) | 21,308 weekly COT index rows (2006-2026) + 93 Fed rate moves + 222 calendar releases | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/lab-03-cot-macro-volatility/lab_03_cot_macro_volatility.ipynb) |

---

## Google Colab URL Pattern and Data Loading

All three teaching labs are synced into the public [`tradinglookup/data`](https://github.com/tradinglookup/data) open-data mirror repository on release. Each 1-click badge resolves to the public GitHub-backed Google Colab URL pattern:

```text
https://colab.research.google.com/github/tradinglookup/data/blob/main/teaching-labs/<lab-folder>/<notebook-name>.ipynb
```

Every notebook is designed for dual-mode reproducibility:
1. **Local / Offline Execution:** When run inside the cloned public data mirror or unzipped lab folder, Cell 1 reads directly from the local `data/` directory using Python standard library modules (`csv`, `math`, `statistics`, `collections`, `datetime`, `random`) with zero third-party installation required.
2. **Cloud Execution (Google Colab):** When launched via the 1-click badge above, Cell 1 detects that local `data/` is absent, downloads the exact frozen CSV snapshot from `raw.githubusercontent.com/tradinglookup/data/main/teaching-labs/<lab-folder>/data/...`, and activates optional `pandas` tables and `matplotlib` charts automatically.
3. **RStudio / Posit Cloud:** Each lab includes a companion `.Rmd` script written in base R (requiring zero CRAN installs) that reproduces the exact statistics and figures directly from `data/`.

---

## Syllabus Integration Notes

- **Empirical Finance / Financial Regulation (Lab 01):** Fits units on retail investor behavior, market transparency mandates, unbalanced panel regressions (pooled OLS vs. firm fixed effects), and overlapping-window autocorrelation. Canonical source page: [https://tradinglookup.com/brokers/cfd-loss-rates/](https://tradinglookup.com/brokers/cfd-loss-rates/).
- **Quantitative Risk Management / Financial Engineering (Lab 02):** Fits units on gambler's ruin, path-dependent stopping times, Monte Carlo variance reduction, Kelly over-betting paradoxes, and contract-design hidden fee structures. Canonical source page: [https://tradinglookup.com/prop-firms/pass-probability-study/](https://tradinglookup.com/prop-firms/pass-probability-study/).
- **Market Microstructure / International Macroeconomics (Lab 03):** Fits units on CFTC Commitments of Traders positioning, event-study publication-lag alignment, central bank policy regimes, and scheduled macroeconomic liquidity clustering. Canonical source pages: [https://tradinglookup.com/markets/](https://tradinglookup.com/markets/) and [https://tradinglookup.com/economic-calendar/](https://tradinglookup.com/economic-calendar/).

---

## Classroom Reuse Terms (CC BY 4.0) and Academic Neutrality

- **Zero commercial contamination:** None of these modules, datasets, or linked canonical pages contain affiliate links, referral codes, sponsored rankings, or commercial recommendations.
- **Permitted classroom use:** Instructors and subject librarians may redistribute these CSVs, notebooks, R Markdown scripts, and problem sets inside university LibGuides, course repositories, and LMS portals under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with standard attribution to TradingLookup and the corresponding Zenodo DOI.
- **Instructor solution keys:** Before publishing a module on a student-facing LMS, instructors may remove `instructor-solution-key.md` from the student distribution packet while retaining `problem-set.md`, the notebook/Rmd, and `data/`.

---

## Automated Local Verification

Run the bundled verification suite from the repository root to execute every code cell across all three notebooks against the live CSV snapshots, validate all R Markdown chunks and column references, check citation schemas, and enforce academic neutrality rules:

```bash
python3 packages/academic-snowball/teaching-labs/verify_labs.py
```
