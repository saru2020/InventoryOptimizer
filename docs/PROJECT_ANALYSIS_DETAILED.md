# Project analysis (detailed)

*Read time: 14 mins*

Based on `main` at [98e48fb](https://github.com/saru2020/InventoryOptimizer/tree/98e48fb36fd479529edba230488d7ff31da94ece) (2025-10-13), analysed on 2026-11-28 and 2026-12-16. Short version: [PROJECT_ANALYSIS.md](PROJECT_ANALYSIS.md).

## Purpose and current status

InventoryOptimizer is a Python tool that generates a year of synthetic daily sales, stock and order data for a few stores and products (SKUs), applies textbook inventory formulas to it and writes the results to 13 CSV files. It accompanies the Medium post linked from the README, whose text is kept in [blog.md](../blog.md). It is a demonstration and learning tool: there is no way to feed it real data without editing the code, and the README's "Custom Data Input" snippet is not called by anything.

A default run builds 3 stores x 3 SKUs x 365 days of 2023 (3,285 rows), raises demand at weekends and by season, is meant to raise it on public holidays too (India, Tamil Nadu by default, through the `holidays` package; never applied, see [R1](#risks-and-known-issues)), and then computes the 16 metrics listed in the README: safety stock, economic order quantity (EOQ), reorder point, daily order quantity, turnover per SKU and per store, and ten analysis tables such as stock-out risk, urgent orders and lead times.

History: seven commits by the owner. The first version landed on 2024-09-10 (`e28cb92`), the README was updated on 2024-09-28, and one commit on 2025-10-13 (`98e48fb`, "enhanced with OMS metrics") added the ten analysis metrics, the tests, `METRICS_DOCUMENTATION.md` and the pre-commit configuration. The repository is public under the MIT licence, with 11 stars and 5 forks on 2026-12-16. No issue has ever been opened. One draft pull request is open (#1, 2026-09-29) with documents, a newer Docker Python and a test workflow; its workflow never ran (see [Tooling and delivery](#tooling-and-delivery)).

The repository description says the tool uses "AI/ML". The main pipeline uses no machine learning; only the legacy script `inventory_optimization_with_graph.py` trains a scikit-learn random forest and k-means on random data.

## Tech stack

| Component | Declared | Resolved in checks | Latest on 2026-12-16 | End of life |
|---|---|---|---|---|
| Python | `FROM python:3.8-slim` in the Dockerfile; nothing else (no `.python-version` or `pyproject.toml`) | 3.8.20 in the image; 3.11.15 and 3.14.4 locally; 3.11.18 and 3.15.3 in `python:*-slim` containers | 3.15.3 | 3.8: 2024-10-07 (passed); 3.10: 2026-10-01 (passed); 3.11: 2027-10-31; 3.15: 2031-10-31 |
| pandas | `>=1.5.0` | 2.0.3 on 3.8; 3.1.2 on 3.11 and newer | 3.1.2 (needs Python 3.11) | |
| numpy | `>=1.21.0` | 1.24.4 on 3.8; 2.4.6 on 3.11; 2.5.5 on 3.14 and 3.15 | 2.5.5 (needs 3.12) | |
| holidays | `>=0.14` | 0.58 on 3.8; 0.111 on 3.11 and newer | 0.111 (needs 3.11) | |
| scikit-learn | `>=1.1.0` | 1.3.2 on 3.8; 1.9.1 on 3.11; 1.10.0 on 3.14 and 3.15 | 1.10.0 (needs 3.12) | |
| matplotlib | `>=3.5.0` | 3.7.5 on 3.8; 3.11.2 on 3.11 and newer | 3.11.2 (needs 3.11) | |

Versions come from the PyPI JSON API and the Python dates from endoflife.date, both read on 2026-12-16; the resolved versions come from installs in this analysis. `requirements.txt` has lower bounds only and there is no lockfile, so every install takes the newest releases the Python version allows. The pipeline and the tests import only pandas, numpy and holidays; scikit-learn and matplotlib (and with them scipy, pillow and fonttools) are needed only by the legacy graph script.

## Architecture

### Files

```
inventory_optimization.py              the pipeline (799 lines), entry point main()
test_inventory_optimization.py         36 unittest tests (504 lines)
inventory_optimization_old.py          2024 version, not used by the pipeline (106 lines)
inventory_optimization_with_graph.py   2024 random forest and plot demo, not used (114 lines)
Dockerfile, run.sh                     build the image and run it with data/ mounted at /data
setup_precommit.py, .pre-commit-config.yaml   local hooks: tests, flake8, isort, black
requirements.txt                       five lower-bounded dependencies
README.md, METRICS_DOCUMENTATION.md, blog.md   documentation
data/                                  13 CSV outputs of a default run and _plot_.png (2.2 MB)
```

### Data flow

```mermaid
flowchart LR
    M["main()"] --> G["generate_synthetic_data()"]
    H["holidays package"] --> G
    G -->|"source.csv"| D[("/data or data/")]
    G --> P["eight pipeline steps"]
    P -->|"output.csv"| D
    P --> S["calculate_inventory_turnover_store()"]
    S -->|"store_turnover.csv"| D
    P --> R["generate_comprehensive_metrics_report()"]
    R -->|"ten *_analysis.csv files"| D
    R --> Q["print_metrics_summary()"]
```

`main()` (`inventory_optimization.py:713`) runs everything on one DataFrame:

1. `generate_synthetic_data()` (`:45`) builds the rows and writes `source.csv`.
2. Eight steps add columns: `demand_forecasting` (7-day rolling mean of sales, `:181`), `classify_inventory` (coefficient of variation, classes A to C, `:194`), `calculate_safety_stock` (`:201`), `calculate_eoq` (`:208`), `calculate_reorder_point` (`:218`), `should_reorder` (`:241`), `calculate_daily_order` (`:246`) and `calculate_inventory_turnover` (`:267`). The result is `output.csv`.
3. `calculate_inventory_turnover_store()` (`:274`) writes `store_turnover.csv`.
4. `generate_comprehensive_metrics_report()` (`:655`) calls the ten analysis functions; `save_metrics_to_csv()` (`:683`) writes each as `<name>_analysis.csv` and `print_metrics_summary()` (`:692`) prints row counts and flag counts.

Output goes to `/data` when that directory exists (`:165`, `:762`), which is the Docker case, and to `data/` under the working directory otherwise. A machine that happens to have a `/data` directory gets the files there.

### Data model

`source.csv` has 13 columns: `Date`, `Store`, `SKU`, `SalesQuantity`, `InventoryLevel`, `UnitCost`, `SellingPrice`, `LeadTime`, `SupplierID`, `Category`, `OrderedDate`, `OrderedQuantity` and `OrderStatus`. The generator (`:45-179`) gives each SKU one of five categories in turn (Electronics, Clothing, Books, Home, Sports) with a base cost, price, demand multiplier and a lead time of 3 to 14 days. For each day, store and SKU it draws a base demand from Poisson(10), multiplies it by the category multiplier, by 1.2 at weekends (`:117`) and by 1.5 from November to January or 1.2 from June to August (`:121-125`), and draws sales from Poisson(demand). A multiplier of 1.3 on holidays (`:113`) is meant to apply as well, but never does (R1). `InventoryLevel` is a fresh random integer from 10 to 99 on every row (`:131`), not a running stock position. One row in ten gets an order placed 1 to 29 days earlier, with a status from its age (`:138-148`).

`output.csv` adds 13 columns: `DemandForecast`, `CV`, `InventoryCategory`, `SafetyStock`, `EOQ`, `ReorderPoint`, `PendingOrders`, `Reorder`, `OrderQuantity`, `OrderPriority`, `TotalSales`, `AverageInventoryLevel` and `InventoryTurnover`. Three analysis files have one row per input row (`excess_inventory`, `stockout_risk`, `days_to_stockout`) and `urgent_orders` one per row that needs a reorder (2,173 by default). `fast_slow_moving`, `profitable_stagnant`, `average_daily_demand`, `lead_time_analysis` and `on_order_analysis` have one row per store and SKU (nine), and `never_sold` lists only items that never sold or sold under 10% of the average, none by default.

There are no external services: no network calls, database, API or credentials. The `holidays` package computes dates locally.

## Getting started, as verified

Prerequisites: Docker, or Python 3.11 or newer. No configuration or environment variables are read.

Docker, with the README's commands and the mount path quoted (built and run on 2026-11-28 on arm64 and on 2026-12-16 as linux/amd64):

```bash
docker build -t inventory_optimizer .
docker run -v "$(pwd)/data:/data" --name inventory_optimizer inventory_optimizer
```

The build takes about 40 seconds and gives a 934 MB image with Python 3.8.20. The run takes under a second and writes the 13 CSV files into `data/`, byte for byte the same as the committed ones. `./run.sh` does the same after `chmod +x run.sh` (the file is not executable in git); it reuses the container name `inventory_optimizer`. README step 2, `mkdir data`, fails with "File exists" because `data/` is in the repository.

Locally (checked with Python 3.11.15 and 3.14.4 on macOS, and with pip in `python:3.11-slim` and `python:3.15-slim` containers):

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python inventory_optimization.py
python test_inventory_optimization.py
```

The run takes about 0.4 seconds and writes to `data/`; on Python 3.11, 3.14 and 3.15 with pandas 3.1 the 13 files are again identical to the committed ones. `python -m unittest -v test_inventory_optimization` runs the same 36 tests. Both test commands rewrite `data/source.csv` with 124 rows, and the script form exits with status 0 even when a test fails.

`python setup_precommit.py` installs pre-commit, flake8, isort and black and the hooks, then exits with status 1, because the lint, import-sort and format hooks fail on the existing code and the test hook changes `data/source.csv`. Once installed, the hooks block every commit until those pass.

There is nothing to deploy: no workflow on `main`, no registry push, no hosting configuration and no GitHub Pages site.

## Code quality

- Structure: one module of small functions, each taking a DataFrame and returning it with new columns. The eight pipeline steps change the DataFrame they are given; the analysis functions copy it first. Docstrings give the formula of each analysis metric.
- Verified defects on the default data (details in [Risks and known issues](#risks-and-known-issues)):
  - The holiday uplift is never applied: `date in holiday_dates` (`:113`) compares a pandas Timestamp with a set of `datetime.date` values, which never match. 0 of the 24 Tamil Nadu holidays of 2023 match (with `.date()` all 24 do), and the default data is identical with and without holidays.
  - `IsAtRisk` is inverted (`:347`): it flags rows whose stock is above safety stock plus lead time demand. 2,195 of the 3,285 rows are below that level and none is flagged; all 1,090 flagged rows are above it, and none of the 958 rows with `RiskLevel` "Critical" is flagged. The run summary prints "Items at stock-out risk: 1090".
  - `UrgencyLevel` is reversed (`:448-452`): scores up to 3 days are "High", 3 to 7 "Medium" and above 7 "Low", while `METRICS_DOCUMENTATION.md` defines above 7 as "Critical". "Critical" is given only to scores of 0 or less, which the reorder filter removes, so it never occurs. For the same rows, `OrderPriority` is "High" for all 56 "Low" rows and "Low" for all 1,115 "High" rows.
  - `TotalProfit` multiplies the margin by the last day's sales (`:479`), not by `TotalSales` as the docstring says, so the profitability ratio and category depend on one day: SKU001 has the same margin in every store but is "Profitable" in Store001 and "Average" in Store002.
  - `DaysSinceLastOrder` uses the first order of the year (`:587`): 364 to 383 days, where the latest orders are 9 to 39 days old.
  - Six `pd.cut` calls start their first bin at 0 without `include_lowest` (`:198`, `:354`, `:413`, `:527`, `:562`, `:594`), so a value of exactly 0 gets no category: an empty shelf has no `RiskLevel`, a never-sold item no `MovementCategory`, constant sales no `InventoryCategory`. The default data has no exact zeros, so the committed outputs are not affected.
- Modelling choices that differ from the documentation (decisions for the owner rather than bugs):
  - `InventoryLevel` is random on every row (`:131`), so everything derived from stock is noise: store turnover is about 250 (244.3, 253.2 and 244.4 by default), and days to stock-out, excess stock and stock-out risk change randomly from day to day.
  - EOQ (`:208-216`) uses the daily demand forecast with a holding cost that `METRICS_DOCUMENTATION.md` calls annual: a forecast of 16.14 gives 25.4 units, against 485.5 with annual demand.
  - Safety stock (`:201-206`) is 1.96 x the standard deviation of daily sales, with no square root of lead time; the documentation maps 1.96 to 97.5% while the code comment says 95%.
  - Store turnover (`:274-280`) is units sold over mean units in stock; the documentation describes it by value.
  - Pending orders are subtracted in `ReorderPoint` (`:234`) and again in `OrderQuantity` (`:253-256`): 29 of the 68 rows with pending orders get a smaller order than one subtraction gives. `calculate_urgent_orders_items` recomputes `OrderQuantity` as the reorder point minus stock (`:441`), which subtracts pending orders only once, through `ReorderPoint`, so `output.csv` and `urgent_orders_analysis.csv` disagree on the same rows.
  - The on-order analysis (`:607-653`) treats every row of the year with a pending status as an open order, so all nine items are overdue, with pending orders 88 to 206 days old on average.
- Error handling: `get_holidays` returns an empty set on any exception (`:41-43`), so an unknown state code or a future removal of the deprecated `state` argument would silently turn holidays off. `warnings.filterwarnings('ignore')` at import (`:11`, and in the test module) hides every warning in the process, including the `holidays` deprecation warning "Arguments prov and state are deprecated, use subdiv='TN' instead."
- Style and dead code: flake8 7.5.0 reports 365 findings in the two hook files (W293 185, E501 107, E302 33, W291 19, F401 9, E128 6, E712 3, F841 1, E402 1, E305 1); black 26.12.0 and isort 9.0.2 would rewrite both. `csv`, `Tuple`, `Optional`, `Union` and `Dict` are imported unused and `service_level` (`:203`) is never read. Output is printed with check-mark characters; there is no logging. Type hints exist on three signatures.

## Testing

`test_inventory_optimization.py` has 36 tests in seven classes: holidays (4), data generation (6), the eight pipeline steps (8), the ten analysis metrics (10), edge cases (5), the report (1) and data integrity (2). They pass on Python 3.8 with pandas 2.0.3 and on 3.11, 3.14 and 3.15 with pandas 3.1.2, in about 0.2 seconds.

- Coverage: 71% of `inventory_optimization.py` (294 statements, 85 missed). `main()`, `save_metrics_to_csv()` and `print_metrics_summary()` are never run, so nothing checks the files a run writes.
- The tests check column presence, value ranges and allowed labels, not values, so all six defects above pass. The holiday test (`:92`) compares Timestamps with dates through `isin`, which matched no rows on pandas 3.1, and accepts holiday sales as low as 80% of normal sales.
- `python test_inventory_optimization.py` prints the failures but exits with status 0 (`:486-504`), so the pre-commit test hook never blocks a commit.
- Every run rewrites the committed `data/source.csv` with the 124-row test data, so the working tree is dirty after the tests and the pre-commit test hook fails with "files were modified by this hook".

## Security

- Secrets: none. gitleaks 8.30.1 found nothing in the tree or in the history of every branch, and the code reads no environment variables or files with credentials. GitHub secret scanning with push protection is on; Dependabot alerts are off.
- Dependencies: on Python 3.11 and newer, pip-audit and osv-scanner found no known vulnerabilities in the resolved set. The Docker image on Python 3.8 resolves pillow 10.4.0 (69 advisories in pip-audit, fixed in releases 12.1.1 to 13.0.0), fonttools 4.57.0 (CVE-2025-66034, fixed in 4.60.2) and scikit-learn 1.3.2 (PYSEC-2024-110, fixed in 1.5.0); osv-scanner groups them into 56 vulnerabilities, 5 rated critical and 35 high. None of the fixed releases installs on Python 3.8. These packages are used only by the legacy graph script, but the image installs them.
- Dockerfile: `pip install --trusted-host pypi.python.org` is unnecessary, as pip downloads from pypi.org and files.pythonhosted.org and the option only turns off certificate checks for the named host. `COPY . /app` with no `.dockerignore` (`.gitignore` even ignores that file name) copies `.git` and `data/` into the image, and the container runs as root, so files it writes to the mounted `data/` are owned by root on Linux hosts.
- Input handling: the tool takes no external input; `main()` parameters are the only interface. `setup_precommit.py` runs pip and pre-commit through `subprocess` with fixed arguments; bandit reports 7 low-severity findings, all there.

## Performance and scalability

A default run takes about 0.4 seconds on Python 3.11 and 3.14 and 0.6 seconds in the Python 3.8 image. 20 stores x 50 SKUs x 365 days (365,000 rows) take 10.0 seconds on Python 3.14; the profile is dominated by the row-wise `apply` calls in `calculate_daily_order` (`:253`, `:259`) and `calculate_reorder_point` (`:228`), and the generator is a Python loop with several random draws per row. Everything is held in memory. For a demonstration this is enough; real data with thousands of SKUs would need vectorized steps.

## Tooling and delivery

- CI: none on `main`. A "Tests" workflow is registered from the branch of draft pull request #1; its only run, on 2026-09-29, never started a job and was closed 30 days later, which matches a run that waited for approval and expired. actionlint finds nothing wrong with that file.
- Hooks: `.pre-commit-config.yaml` defines four local hooks (tests, flake8, isort, black) run with the system Python; they are not installed in a fresh clone, and on the current code all four fail.
- Container: a single-stage image on `python:3.8-slim`, 934 MB, running as root. `run.sh` builds and runs it; shellcheck warns about the unquoted `$(pwd)/data` (SC2046) and hadolint about the pip cache (DL3042).
- Packaging and environments: no `pyproject.toml`, no pinned versions, no environment files.
- Deployment: none. No workflow on `main`, no deployments, no webhooks and no GitHub Pages site. The account's Vercel and Firebase App Hosting apps receive pushes, but they have never created a check run or a deployment in this repository.

## Documentation

- [README.md](../README.md): setup, metric list and output files, mostly accurate. Wrong or missing at 98e48fb: Docker as the only requirement (`:17`); `mkdir data` (`:35`) failing; the Safety Stock, Store Turnover and Excess Inventory formulas in the metrics table (`:98`, `:103`, `:104`); the output schema table listing `ExcessInventory`, `StockoutRisk` and `DaysToStockout`, which are in the analysis files and not in `output.csv` (`:127-135`); store turnover examples of 2.0, 1.7 and 1.5 against about 250 from a run (`:137-143`); no warning that the pre-commit setup fails (`:204-208`); a custom data loader without `OrderedQuantity` and `OrderStatus`, which stops with a `KeyError`, and without date parsing, which stops with a `TypeError` (`:221-235`); "All metrics support customization", where only the excess threshold is a parameter (`:240`); a leftover template sentence at the end (`:253`). These are corrected alongside these documents. The table's profit formula (`:109`) is the intended one, which the code does not follow yet (IMP-03).
- [METRICS_DOCUMENTATION.md](../METRICS_DOCUMENTATION.md): the intended formulas. Several statements do not match the code: the safety stock formula, "uses coefficient of variation" and lead time variability (`:37-55`); EOQ with annual demand, configurable costs and demand variability (`:65-82`); "Integrates with order management systems" (`:140`); a rolling average for inventory levels (`:165`); store turnover by value (`:177-192`); the excess inventory formula without the 1.5 threshold (`:206`); a configurable low-sales threshold (`:283`); percentile-based fast and slow classes where the code uses fixed thresholds (`:299-311`); the "Moderate" profitability class, which the code calls "Average" (`:360`); lead time variance per supplier (`:440-458`); and parallel processing, chunking, caching and configurable thresholds (`:510-515`), none of which exist. These are corrected alongside these documents. The urgency levels and the total profit formula describe the intended behaviour, which the code does not follow yet (IMP-02, IMP-03).
- [blog.md](../blog.md): the published post, describing the 2024 version; for example, its reorder point uses "the safety stock level and the average inventory level", which is `inventory_optimization_old.py`. It is left as published.

## Risks and known issues

| ID | Severity | Issue | Evidence | Plan |
|---|---|---|---|---|
| R1 | High | Holiday uplift never applied | `inventory_optimization.py:113`; data identical with and without holidays | IMP-01 |
| R2 | High | `IsAtRisk` flags the wrong rows | `:347`; 0 of 2,195 understocked rows flagged | IMP-02 |
| R3 | High | `UrgencyLevel` reversed, "Critical" never given | `:448-452` | IMP-02 |
| R4 | High | Docker image on Python 3.8, end of life since 2024-10-07, with known advisories in pillow, fonttools and scikit-learn | `Dockerfile:2`; [Security](#security) | IMP-04 |
| R5 | Medium | `TotalProfit` from one day's sales | `:479` | IMP-03 |
| R6 | Medium | `DaysSinceLastOrder` from the first order | `:587` | IMP-03 |
| R7 | Medium | Failing tests do not fail the test script, and tests rewrite `data/source.csv` | `test_inventory_optimization.py:486-504` | IMP-05 |
| R8 | Medium | No CI, so none of this is checked on a change | no `.github/` on `main` | IMP-06 |
| R9 | Medium | Stock-derived metrics are noise because stock is random each day | `:131` | IMP-07 |
| R10 | Medium | Formulas differ from the documentation (EOQ units, safety stock, store turnover, pending orders) | [Code quality](#code-quality) | IMP-08 |
| R11 | Low | Zero values left without a category | six `pd.cut` calls | IMP-03 |
| R12 | Low | Pre-commit hooks fail on the current code; the setup script exits with status 1 | `.pre-commit-config.yaml`, `setup_precommit.py` | IMP-09 |
| R13 | Low | Unpinned dependencies; graph-only packages installed everywhere | `requirements.txt` | IMP-10 |
| R14 | Low | All warnings hidden; holiday errors swallowed | `:11`, `:41-43` | IMP-11 |
| R15 | Low | 2.2 MB of generated output tracked in git | `data/` | IMP-12 |
| R16 | Low | Legacy scripts write `source.csv` and `output.csv` with other columns into the same folder and fail without `/data` | `inventory_optimization_old.py:25`, `inventory_optimization_with_graph.py:24` | IMP-13 |
| R17 | Low | On-order analysis counts every pending row of the year | `:607-653` | IMP-16 |
| R18 | Low | Container runs as root | `Dockerfile` | IMP-17 |

## Strengths

- Small and readable: one module, one function per metric, each analysis function documenting its formula.
- Deterministic: with the default seed a run reproduces the committed outputs byte for byte on every Python version tried (3.8, 3.11, 3.14 and 3.15) with pandas 2.0 and 3.1.
- Self-contained: no credentials, network or services, and the Docker path works from a fresh clone.
- A test suite exists, runs in a fraction of a second and passes on all of those versions.
- `METRICS_DOCUMENTATION.md` states the intent of every metric, which made the defects above easy to confirm.

Next steps are in the [detailed improvement plan](IMPROVEMENT_PLAN_DETAILED.md).
