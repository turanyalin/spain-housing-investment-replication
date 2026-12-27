# EU housing and manufacturing investment

[![Reproduce](https://github.com/turanyalin/spain-housing-investment-replication/actions/workflows/reproduce.yml/badge.svg)](https://github.com/turanyalin/spain-housing-investment-replication/actions/workflows/reproduce.yml)

Replication code and archived public data for **House Prices and Manufacturing Investment in the European Union: Panel Evidence and the Spanish Credit Channel**, by Turan Yalin Celik (30 October 2026).

## Reviewer's guide

**Question.** Are rising real house prices associated with lower manufacturing investment outside real estate? Housing booms can redirect bank credit toward property, but higher property values can also relax firms' collateral constraints, so the net relationship is an empirical question.

**Data.** A harmonized country-year panel of the 27 current EU countries, built from archived Eurostat national accounts (manufacturing gross fixed capital formation, equipment, intellectual property products, and GDP, in chain-linked volumes) and BIS real residential property prices distributed by FRED. The baseline has **656 growth observations over 1996–2024**.

**Methods.**
- Annual log growth (× 100) computed on a complete country-year calendar, so missing years are never bridged.
- OLS with country and year fixed effects, estimated with explicit indicators.
- Standard errors clustered by country and year (Cameron, Gelbach, and Miller, 2011), with finite-sample corrections and t inference on min(G_c, G_t) − 1 degrees of freedom.
- Sensitivity checks across investment components, country exclusions, time windows, a balanced 2010–2024 sample, and country-only clustering; leave-one-country-out influence checks.
- Spain national time-series benchmarks with calendar-aware Newey–West standard errors.

**Main result.** The house-price coefficient is **0.010** after controlling for real GDP growth, with two-way clustered SE **0.173** and 95% CI **[-0.347, 0.366]**. The estimates are interpreted as conditional associations, not causal effects.

**Pipeline architecture.**

| Stage | Module | What it does |
| --- | --- | --- |
| Ingest | [panel/data.py](panel/data.py) | Verifies archived source hashes, decodes Eurostat JSON-stat responses, converts quarterly BIS/FRED house prices to annual means, merges on country-year, and computes growth and lags |
| Estimate | [panel/models.py](panel/models.py) | Fits the two-way fixed-effects specifications with two-way clustered inference and defines every sensitivity sample |
| Verify | [panel/verify.py](panel/verify.py) | Independently recomputes slopes by alternating projections and clustered covariances by direct score aggregation |
| Report | [panel/reporting.py](panel/reporting.py) | Writes tidy CSV/JSON results, LaTeX tables, numerical text macros, and vector figures used by the manuscript |
| Orchestrate | [reproduce.py](reproduce.py) | Checks hashes, runs both analyses, runs verification, and compares outputs with frozen numerical references |

**Where to start reading:** [panel/data.py](panel/data.py) → [panel/models.py](panel/models.py) → [panel/verify.py](panel/verify.py) → [panel/reporting.py](panel/reporting.py). The [code walkthrough](docs/code_walkthrough.md) shows how these steps connect.

**Why there are two analysis folders.** [panel/](panel/README.md) contains the main EU27 panel analysis. [replication/](replication/README.md) preserves the original Spain-only time-series analysis, including its archived data and its calendar-gap HAC implementation. Keeping it unchanged lets readers compare the national benchmarks reported in the paper with the panel results and reproduce the earlier release exactly.

## Reproduce everything

Use **Python 3.12** and run from the repository root:

~~~bash
git clone https://github.com/turanyalin/spain-housing-investment-replication.git
cd spain-housing-investment-replication
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py
python -m unittest discover -s tests -v
~~~

On Windows, create the environment with `py -3.12 -m venv .venv` and activate `.venv\Scripts\Activate.ps1` in PowerShell. A repository ZIP also works in place of Git.

| Command | Purpose |
| --- | --- |
| `python reproduce.py` (or `make reproduce`) | Rebuilds the 12 EU panel specifications and 13 Spain specifications, runs independent statistical checks, and compares results with archived references |
| `python -m unittest discover -s tests -v` (or `make test`) | Runs the unit tests |
| `make paper` | Reproduces the analyses and compiles `main.tex` to `main.pdf` |

All numerical analysis uses the archived public-source responses; no API key or live download is needed after installing Python dependencies. Installing packages requires internet access. Generated output files are overwritten on each run. A successful run ends with a message confirming that the 12 EU panel models, 13 Spain models, independent statistical checks, and archived numerical outputs were verified.

GitHub Actions reruns the reproduction and the test suite on every push.

## Build the paper

Install a TeX distribution with pdfLaTeX, BibTeX, and `latexmk`, then run `make paper`, or:

~~~bash
python reproduce.py
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
~~~

The committed generated snippets also allow direct LaTeX compilation without Python. For Overleaf, upload a repository ZIP and select `main.tex`. The manuscript loads the generated panel tables, coverage table, numerical macros, and figures; literature estimates, source descriptions, and much of the numerical discussion remain manuscript text.

## Output guide

| Location | Contents |
| --- | --- |
| [panel/raw/](panel/README.md) | Four Eurostat JSON responses, 27 BIS/FRED quarterly CSV files, and their URL/hash manifest |
| [panel/output/panel_data.csv](panel/output/panel_data.csv) | Complete country-year calendar, levels, growth, lags, source flags, and baseline eligibility |
| [panel/output/panel_results.json](panel/output/panel_results.json) | All 12 panel fits, exact model samples, slopes, focal covariance matrices, summaries, and country influence |
| [panel/output/panel_regressions.csv](panel/output/panel_regressions.csv) | Tidy coefficients, standard errors, intervals, p-values, and cluster counts |
| [panel/output/verification.json](panel/output/verification.json) | Independent fixed-effects and covariance checks for each panel model |
| [panel/output/country_coverage.csv](panel/output/country_coverage.csv) | Country-specific starts, ends, and omitted years |
| [panel/output/](panel/README.md) | Generated panel LaTeX tables, numerical-text macros, and vector figures |
| [replication/](replication/README.md) | Preserved Spain data, specifications, calendar-gap HAC, and outputs |
| [tables/](tables/README.md), [figures/](figures/README.md) | Generated Spain benchmark tables and figures |
| [tests/](tests/test_panel.py) | Calendar-gap, ingestion, panel-merge, within-transformation, and cluster-covariance checks |

## Refreshing sources

Exact reproduction uses the archived snapshot. To fetch a new vintage without overwriting it:

~~~bash
python -m panel.download --output-dir /path/to/new-snapshot
~~~

`--refresh` explicitly replaces an existing snapshot. Downloading fresh observations may change coverage and estimates; update the source manifest, references, manuscript, and tests as a deliberate new release. Do not change input hashes merely to suppress a reproduction error. See the [panel guide](panel/README.md) for filters and inference conventions.

## Reuse and citation

The Python code, documentation, and build configuration use the [MIT License](LICENSE). Third-party data, the manuscript, bibliography, and data-derived files retain their respective rights. Preserve attribution to Eurostat, national sources, the BIS Residential Property Price database, and FRED; see the exact archived URLs and provider terms linked in the [panel guide](panel/README.md).

Use [CITATION.cff](CITATION.cff) and cite the repository commit used. The repository URL is retained for continuity with the original Spain release.
