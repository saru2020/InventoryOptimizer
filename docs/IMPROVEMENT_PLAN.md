# Improvement plan

*Read time: 1 min*

For `main` at [98e48fb](https://github.com/saru2020/InventoryOptimizer/tree/98e48fb36fd479529edba230488d7ff31da94ece) (2025-10-13). Six items have pull requests and the README and metrics documentation corrections (IMP-18) come with this plan; the rest are proposed. There are no open issues.

- **IMP-04, P0:** Build the Docker image on Python 3.15 instead of 3.8, without the packages with known advisories and without `.git` and `data/`. Addressed in [#4](https://github.com/saru2020/InventoryOptimizer/pull/4).
- **IMP-01 to IMP-03, P1:** Apply the holiday uplift, flag understocked items as at risk, order the urgency levels as documented, and correct total profit, days since the last order and zero values. Addressed in [#3](https://github.com/saru2020/InventoryOptimizer/pull/3).
- **IMP-05, P1:** Make the test script fail when a test fails, stop the tests rewriting `data/`, and test the files a run writes. Addressed in [#5](https://github.com/saru2020/InventoryOptimizer/pull/5).
- **IMP-06, P1:** Run the tests on Python 3.11 and 3.15, and in the Docker image, on every pull request. Addressed in [#2](https://github.com/saru2020/InventoryOptimizer/pull/2).
- **IMP-07, P1:** Simulate a running stock level, so that turnover, days to stock-out and the other stock-based metrics mean something. Proposed.

Next come IMP-12, regenerating or untracking the sample outputs in `data/` once the fixes are merged, and IMP-09, making the pre-commit hooks pass.

[Detailed improvement plan](IMPROVEMENT_PLAN_DETAILED.md).
