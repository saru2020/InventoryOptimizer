# Improvement plan (detailed)

*Read time: 14 mins*

For `main` at [98e48fb](https://github.com/saru2020/InventoryOptimizer/tree/98e48fb36fd479529edba230488d7ff31da94ece) (2025-10-13), written on 2026-12-16. Short version: [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md). Evidence: [detailed analysis](PROJECT_ANALYSIS_DETAILED.md).

Priorities run from P0 (critical or security) to P3 (long term). Six items have pull requests and IMP-18 is done alongside these documents; the rest are proposed. The four code pull requests change different files, except that the test and fix pull requests both add tests to `test_inventory_optimization.py` in different places; they merge cleanly in any order and give the same result (checked by merging them in four orders). The other pull requests run CI only once IMP-06 is on `main` (its own pull request runs the checks), so IMP-06 is best merged first.

| ID | Priority | Item | Status |
|---|---|---|---|
| IMP-01 | P1 | Apply the holiday uplift | Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3) |
| IMP-02 | P1 | Correct the stock-out risk flag and the urgency levels | Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3) |
| IMP-03 | P1 | Correct total profit, days since the last order and zero values | Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3) |
| IMP-04 | P0 | Build the Docker image on a supported Python | Addressed in [#4](https://github.com/saru2020/InventoryOptimizer/pull/4) |
| IMP-05 | P1 | Make the tests fail properly, leave `data/` alone and cover the outputs | Addressed in [#5](https://github.com/saru2020/InventoryOptimizer/pull/5) |
| IMP-06 | P1 | Run the tests and the image in CI | Addressed in [#2](https://github.com/saru2020/InventoryOptimizer/pull/2) |
| IMP-07 | P1 | Simulate a stock position instead of random stock | Proposed |
| IMP-08 | P2 | Decide the EOQ, safety stock, store turnover and pending order formulas | Proposed |
| IMP-09 | P2 | Make the pre-commit hooks pass, then lint in CI | Proposed |
| IMP-10 | P2 | Constrain dependencies and separate the legacy script's | Proposed |
| IMP-11 | P2 | Stop hiding warnings and holiday lookup errors | Proposed |
| IMP-12 | P2 | Regenerate or stop tracking the sample outputs in `data/` | Proposed |
| IMP-13 | P3 | Retire or move the legacy scripts | Proposed |
| IMP-14 | P3 | Vectorize the row-wise steps | Proposed |
| IMP-15 | P3 | Accept real data and parameters from the command line | Proposed |
| IMP-16 | P3 | Count only open orders in the on-order analysis | Proposed |
| IMP-17 | P3 | Run the container as a non-root user | Proposed |
| IMP-18 | P2 | Correct the README and the metrics documentation | Addressed alongside these documents |

## Fixes

### IMP-01, P1: Apply the holiday uplift

- Problem and evidence: `generate_synthetic_data` checks `date in holiday_dates` (`inventory_optimization.py:113`), where `date` is a pandas Timestamp and the set holds `datetime.date` values, so no date ever matches and the holiday uplift (30% in the code) that the blog and the README's holiday configuration describe is never applied. `get_holidays` also passes `state=`, which the `holidays` package deprecates in favour of `subdiv=`; its broad `except` (`:41-43`) would turn holidays off silently once the old name is removed. See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: compare `date.date()` with the set, and call `holidays.IN` and `holidays.US` with `subdiv=state`, which every release allowed by `holidays>=0.14` accepts.
- Benefit: holiday demand behaves as documented, and the deprecation is gone before it turns into a silent failure.
- Effort: S. Risk: medium; every default output changes, because the uplift changes the random draws after the first holiday.
- Dependencies: none. IMP-12 decides what happens to the committed outputs.
- Acceptance criteria: with `get_holidays` patched to return every day of January 2023, total sales are more than 20% higher than with no holidays (measured: 2,618 against 2,031); `get_holidays('IN', 'TN', [2023])` raises no `DeprecationWarning` about `state` and still returns 24 dates.
- Status: Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3).

### IMP-02, P1: Correct the stock-out risk flag and the urgency levels

- Problem and evidence: `IsAtRisk` is `StockoutRisk < 0` (`:347`), which flags items with more stock than safety stock plus lead time demand: none of the 2,195 understocked rows is flagged. `UrgencyLevel` (`:448-452`) labels scores of 0 to 3 days "High" and above 7 "Low", the reverse of `METRICS_DOCUMENTATION.md`, and never gives "Critical". See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: `IsAtRisk = StockoutRisk > 0`; urgency bins up to 1 day "Low", 1 to 3 "Medium", 3 to 7 "High" and above 7 "Critical", as documented.
- Benefit: the two lists that drive ordering decisions point at the right items; the run summary's "Items at stock-out risk" counts understocked rows.
- Effort: S. Risk: low.
- Dependencies: none.
- Acceptance criteria: a two-item test flags only the understocked item; scores of 0.5, 2, 5 and 10 days give Low, Medium, High and Critical. On the default data every understocked row is flagged and no other (measured on the branch: 2,192 of 3,285), and "Critical" urgency appears (43 rows).
- Status: Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3).

### IMP-03, P1: Correct total profit, days since the last order and zero values

- Problem and evidence: `TotalProfit` multiplies the margin by the last day's sales (`:479`); `DaysSinceLastOrder` counts from the first order of the year (`:587`), giving 364 to 383 days; six `pd.cut` calls drop values of exactly 0 (`:198`, `:354`, `:413`, `:527`, `:562`, `:594`), so an empty shelf has no risk level and a never-sold item no movement class. See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: multiply by `TotalSales`; aggregate `OrderedDate` with `max`; pass `include_lowest=True` to the six calls.
- Benefit: profitability ranks items by their margin instead of one day's sales, days since the last order mean what they say (4 to 35 days on the branch), and edge cases get the most urgent or lowest class instead of an empty cell.
- Effort: S. Risk: low.
- Dependencies: none.
- Acceptance criteria: two days of 3 and 5 units at a margin of 5 give a total profit of 40; orders on the 2nd and 8th of January give 2 days on the 10th; zero stock is "Critical" in both risk tables, a never-sold item "Slow Moving", constant sales class "A", zero variability "Stable" and a zero lead time "Short".
- Status: Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3).

### IMP-08, P2: Decide the EOQ, safety stock, store turnover and pending order formulas

- Problem and evidence: the code and `METRICS_DOCUMENTATION.md` disagree on four formulas. EOQ uses daily demand with a holding cost the documentation calls annual (25.4 units where annual demand gives 485.5); safety stock has no square root of lead time and its z of 1.96 is labelled 95%; store turnover uses units rather than value; pending orders are subtracted from the reorder point and again from the order quantity, while `calculate_urgent_orders_items` (`:441`) subtracts them only once, through `ReorderPoint`. See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: choose one definition for each, implement it with a test, and keep the documentation in step (the corrected documentation now describes what the code does).
- Benefit: order quantities and stock levels a reader can trust and compare with textbook values.
- Effort: M. Risk: medium; changes every order quantity.
- Dependencies: IMP-07 makes the effect visible.
- Acceptance criteria: one test per formula with hand-computed values; `output.csv` and `urgent_orders_analysis.csv` agree on `OrderQuantity`.
- Status: Proposed.

### IMP-11, P2: Stop hiding warnings and holiday lookup errors

- Problem and evidence: `warnings.filterwarnings('ignore')` at import (`:11`, and in the test module) silences every warning in the process, which hid the `holidays` deprecation; `get_holidays` returns an empty set on any exception (`:41-43`). See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: remove the global filter (or narrow it to the specific pandas warnings it was meant for) and print a one-line notice when the holiday lookup fails.
- Benefit: upgrades and bad country or state codes show up instead of silently changing results.
- Effort: S. Risk: low.
- Dependencies: none.
- Acceptance criteria: a run on the latest dependencies prints no warnings; `get_holidays('IN', 'INVALID_STATE')` reports the problem.
- Status: Proposed.

### IMP-16, P3: Count only open orders in the on-order analysis

- Problem and evidence: `calculate_on_order_analysis` (`:607-653`) sums every row of the year whose status is Pending, Confirmed, Shipped or In Transit, so all nine items are overdue and the on-order quantities are a year's worth of orders. See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: keep, per order, only its latest status, and count an order as open only if it is not delivered by the analysis date.
- Benefit: a usable view of the order pipeline.
- Effort: M. Risk: low.
- Dependencies: IMP-07, which needs the same order model.
- Acceptance criteria: a test with one delivered and one open order reports only the open one.
- Status: Proposed.

## Upgrades

### IMP-04, P0: Build the Docker image on a supported Python

- Problem and evidence: `Dockerfile:2` uses `python:3.8-slim`; Python 3.8 reached end of life on 2024-10-07 and the image last changed on 2024-09-28. pip resolves pillow 10.4.0, fonttools 4.57.0 and scikit-learn 1.3.2 there, which have known advisories fixed only in releases that need a newer Python. `--trusted-host pypi.python.org` is unnecessary, and `COPY . /app` with no `.dockerignore` puts `.git` and `data/` in the image. `run.sh` breaks when the folder path has a space (shellcheck SC2046). See [Security](PROJECT_ANALYSIS_DETAILED.md#security).
- Proposed change: `FROM python:3.15-slim` (3.15.3, supported until 2031-10-31), `pip install --no-cache-dir` without `--trusted-host`, a `.dockerignore` for `.git`, `data`, caches and virtual environments (and drop `.dockerignore` from `.gitignore`), and quote the mount path in `run.sh`.
- Target versions and breaking changes: in the image, Python 3.15.3 with pandas 3.1.2, numpy 2.5.5, holidays 0.111, scikit-learn 1.10.0 and matplotlib 3.11.2. No code change is needed: the tests pass in the image and a run writes the same 13 files as before, byte for byte.
- Migration: rebuild the image (`docker build -t inventory_optimizer .` or `./run.sh`).
- Benefit: a base image that still gets security fixes, no known vulnerable packages, and a smaller build context.
- Effort: S. Risk: low.
- Dependencies: none.
- Acceptance criteria: the image builds; `python -m unittest test_inventory_optimization` passes inside it; a run with `data/` mounted writes the same 13 CSV files as the Python 3.8 image; `/app` contains no `.git` or `data`; pip-audit and osv-scanner report nothing for the image's packages; `./run.sh` works from a folder whose path has a space.
- Status: Addressed in [#4](https://github.com/saru2020/InventoryOptimizer/pull/4).

### IMP-10, P2: Constrain dependencies and separate the legacy script's

- Problem and evidence: `requirements.txt` has lower bounds only, so each install picks up new major versions (pandas 3 and numpy 2 arrived this way); scikit-learn and matplotlib, with scipy, pillow and fonttools, are installed everywhere but used only by `inventory_optimization_with_graph.py`. See [Tech stack](PROJECT_ANALYSIS_DETAILED.md#tech-stack).
- Proposed change: add upper bounds below the next major version (for example `pandas>=2.0,<4`), or a pinned `constraints.txt` that CI uses; move scikit-learn and matplotlib to `requirements-graph.txt`, or remove them with IMP-13.
- Benefit: reproducible installs, and about 300 MB less in the image: scikit-learn, scipy, matplotlib, fonttools and pillow take 305 of the 506 MB of installed packages on Python 3.15.
- Effort: S. Risk: low.
- Dependencies: IMP-06 to check the pinned set; IMP-13.
- Acceptance criteria: CI passes with the constrained set; `pip install -r requirements.txt` no longer installs scikit-learn or matplotlib.
- Status: Proposed.

## Enhancements

### IMP-07, P1: Simulate a stock position instead of random stock

- Problem and evidence: `InventoryLevel` is a new random integer from 10 to 99 on every row (`:131`), unrelated to sales and orders, so store turnover is about 250 and every stock-based metric (days to stock-out, excess stock, stock-out risk, reorder decisions) changes randomly each day. See [Code quality](PROJECT_ANALYSIS_DETAILED.md#code-quality).
- Proposed change: start each store and SKU with an opening stock, subtract each day's sales, and add an order's quantity when it arrives after its lead time, with orders placed by the reorder rule.
- Benefit: the demonstration shows inventory behaviour that a reader can follow, and the reorder logic is exercised for real.
- Effort: M. Risk: medium; changes the data model and every output.
- Dependencies: IMP-01 to IMP-03 first; IMP-08 and IMP-16 build on it.
- Acceptance criteria: stock on day n equals stock on day n-1 minus sales plus receipts, for every row; store turnover falls to a plausible range for the chosen opening stock.
- Status: Proposed.

### IMP-14, P3: Vectorize the row-wise steps

- Problem and evidence: `df.apply(..., axis=1)` in `calculate_reorder_point` (`:228`) and `calculate_daily_order` (`:253`, `:259`) dominates the run time: 365,000 rows take 10.0 seconds. See [Performance and scalability](PROJECT_ANALYSIS_DETAILED.md#performance-and-scalability).
- Proposed change: replace them with `Series.where`, `np.maximum` and `np.select`.
- Benefit: larger simulations in seconds.
- Effort: S. Risk: low with the tests from IMP-05.
- Dependencies: IMP-05.
- Acceptance criteria: identical outputs, and 365,000 rows in under 3 seconds.
- Status: Proposed.

### IMP-15, P3: Accept real data and parameters from the command line

- Problem and evidence: the README's "Custom Data Input" section shows a loader that nothing calls, and `main()` parameters (country, state, dates, stores, SKUs, seed) can only be changed by editing the code. See [Purpose and current status](PROJECT_ANALYSIS_DETAILED.md#purpose-and-current-status).
- Proposed change: an `argparse` interface with `--input <csv>` (validated against the 13 columns, dates parsed) and the existing parameters as options, also usable through `docker run ... inventory_optimizer python inventory_optimization.py --input /data/my.csv`.
- Benefit: the tool can be tried on real data.
- Effort: M. Risk: low.
- Dependencies: IMP-07 makes the outputs meaningful for real stock data.
- Acceptance criteria: a run on a CSV with the 13 columns writes the 13 outputs; a missing column gives a clear error.
- Status: Proposed.

## Testing

### IMP-05, P1: Make the tests fail properly, leave `data/` alone and cover the outputs

- Problem and evidence: `python test_inventory_optimization.py`, the command in the README and the pre-commit hook, exits with status 0 when a test fails (`test_inventory_optimization.py:486-504`); every test run rewrites the committed `data/source.csv`; `main()`, `save_metrics_to_csv()` and `print_metrics_summary()` have no tests (coverage 71%). See [Testing](PROJECT_ANALYSIS_DETAILED.md#testing).
- Proposed change: exit with status 1 on failure; run the suite in a temporary directory; add tests for the files and summary a run writes.
- Benefit: the hook and CI can trust the result, and running the tests leaves the working tree clean.
- Effort: S. Risk: low; test file only.
- Dependencies: none.
- Acceptance criteria: 39 tests pass; a deliberately broken assertion makes the script exit with status 1; `data/` is unchanged after a run; coverage rises to 95%.
- Status: Addressed in [#5](https://github.com/saru2020/InventoryOptimizer/pull/5).

## Developer experience

### IMP-06, P1: Run the tests and the image in CI

- Problem and evidence: `main` has no workflow, so the defects above went unnoticed; draft pull request #1's workflow never ran. See [Tooling and delivery](PROJECT_ANALYSIS_DETAILED.md#tooling-and-delivery).
- Proposed change: one workflow on pull requests and pushes to `main`, with a read-only token, timeouts and cancellation of superseded runs: tests on Python 3.11 (the oldest supported release) and 3.15 with `python -m unittest`, which fails on a failing test even before IMP-05; and a job that builds the image, runs the tests inside it and runs the tool with `/data` mounted, expecting 13 CSV files.
- Benefit: every change is checked on the supported Python range and in the image users run.
- Effort: S. Risk: low; it deploys nothing.
- Dependencies: none. Until IMP-04 is merged the image job tests the Python 3.8 image.
- Acceptance criteria: actionlint reports nothing; both jobs pass on `main` and with each of the other pull requests merged.
- Status: Addressed in [#2](https://github.com/saru2020/InventoryOptimizer/pull/2).

### IMP-09, P2: Make the pre-commit hooks pass, then lint in CI

- Problem and evidence: with the configured hooks installed, flake8 reports 365 findings, black and isort rewrite both files and the test hook changes `data/source.csv`, so `python setup_precommit.py` exits with status 1 and every commit is blocked. See [Tooling and delivery](PROJECT_ANALYSIS_DETAILED.md#tooling-and-delivery).
- Proposed change: one formatting commit (black and isort), a flake8 setting that matches black's 88-character lines, fixes for the remaining findings (unused imports, `== True` comparisons), then a lint step in CI.
- Benefit: the hooks the README recommends work, and style stops drifting.
- Effort: S. Risk: low, but it touches every line of both files, so merge open pull requests first.
- Dependencies: IMP-05 (test hook), IMP-06 (CI); merge the other code pull requests first.
- Acceptance criteria: `pre-commit run --all-files` passes on a fresh clone; `python setup_precommit.py` exits with status 0.
- Status: Proposed.

## Security

### IMP-17, P3: Run the container as a non-root user

- Problem and evidence: the image has no `USER`, so the tool runs as root and, on Linux hosts, writes root-owned files into the mounted `data/`. See [Security](PROJECT_ANALYSIS_DETAILED.md#security).
- Proposed change: add a user in the Dockerfile and document `docker run --user "$(id -u):$(id -g)"`, or create the files with the caller's ID.
- Benefit: least privilege and files the user can delete without `sudo`.
- Effort: S. Risk: low, but the mounted folder must be writable by that user, which needs a decision on how `run.sh` handles it.
- Dependencies: IMP-04.
- Acceptance criteria: `docker run` with `data/` mounted leaves files owned by the calling user on Linux.
- Status: Proposed.

## Infrastructure and repository hygiene

### IMP-12, P2: Regenerate or stop tracking the sample outputs in `data/`

- Problem and evidence: `data/` holds 13 CSV files and `_plot_.png` (2.2 MB) that a default run reproduces byte for byte; IMP-01 to IMP-03 change 12 of the 13 files, so the committed copies will no longer match the code. `.gitignore` already has `data/` and `*.csv` commented out. See [Architecture](PROJECT_ANALYSIS_DETAILED.md#architecture).
- Proposed change: either regenerate the files after IMP-01 to IMP-03 merge (`python inventory_optimization.py`) and keep them as samples, or remove them from git and ignore them, keeping one small example in the README.
- Benefit: samples that match the code, or a smaller repository.
- Effort: S. Risk: low.
- Dependencies: IMP-01 to IMP-03.
- Acceptance criteria: a default run leaves `git status` clean.
- Status: Proposed.

### IMP-13, P3: Retire or move the legacy scripts

- Problem and evidence: `inventory_optimization_old.py` and `inventory_optimization_with_graph.py` are the 2024 versions. They write `source.csv` and `output.csv` with other columns into `/data`, overwriting the main pipeline's files, fail without `/data`, and are the only users of scikit-learn and matplotlib; `data/_plot_.png` comes from the second one. See [Architecture](PROJECT_ANALYSIS_DETAILED.md#architecture).
- Proposed change: delete them, or move them to `examples/` with their own output names.
- Benefit: less confusion about which script is the tool, and lighter dependencies (IMP-10).
- Effort: S. Risk: low.
- Dependencies: none.
- Acceptance criteria: no script other than `inventory_optimization.py` writes to `data/`.
- Status: Proposed.

## Documentation

### IMP-18, P2: Correct the README and the metrics documentation

- Problem and evidence: the README lists Docker as the only requirement, has a `mkdir data` step that fails, three formulas and an output table that do not match the code, store turnover examples of 2.0, 1.7 and 1.5 against about 250, no warning about the failing hooks, and a custom data loader that stops with a `KeyError`. `METRICS_DOCUMENTATION.md` describes formulas, classes and features (parallel processing, caching, configurable thresholds) the code does not have. See [Documentation](PROJECT_ANALYSIS_DETAILED.md#documentation).
- Proposed change: correct each statement to what the code does, add a Documentation section linking these documents, and leave `blog.md` as published.
- Benefit: a reader can rely on the README and the metric descriptions.
- Effort: S. Risk: low.
- Dependencies: none; once IMP-08 decides the formulas, update the same lines.
- Acceptance criteria: every formula and class in the README and `METRICS_DOCUMENTATION.md` matches the code; the custom data loader runs on `data/source.csv`.
- Status: Addressed alongside these documents.

## Open issues and pull requests

There are no open issues, and none has ever been opened.

Draft pull request #1 (2026-09-29) proposes documents, `python:3.12-slim` in the Dockerfile, a test workflow, the test script's exit status and clean-ups of unused imports and an unused variable. Its workflow never ran, and the pull requests above cover each part: the exit status in IMP-05, the workflow in IMP-06 (on Python 3.11 and 3.15 and the image), the Docker change in IMP-04 (Python 3.12 has been receiving security fixes only since 2025-04-02, so 3.15 is used), and the documents and README corrections in IMP-18. The clean-ups are left to IMP-09. Once these pull requests are merged, #1 can be closed.

## Suggested order

1. Quick wins, ready as pull requests: IMP-06 (CI), then IMP-05, IMP-04, IMP-01 to IMP-03 and IMP-18 in any order.
2. Next: IMP-12 (regenerate or untrack `data/` after the fixes), IMP-11, IMP-10 and IMP-13, then IMP-09 once no other pull request is open.
3. Later: IMP-07, then IMP-08 and IMP-16 on the new stock model; IMP-14, IMP-15 and IMP-17 when the tool is used beyond the demonstration.
