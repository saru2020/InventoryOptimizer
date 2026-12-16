# Project analysis

*Read time: 1 min*

Based on `main` at [98e48fb](https://github.com/saru2020/InventoryOptimizer/tree/98e48fb36fd479529edba230488d7ff31da94ece) (2025-10-13).

InventoryOptimizer is a demonstration tool that accompanies a Medium post. It generates a year of synthetic daily sales, stock and orders for three stores and three products, applies textbook inventory formulas (rolling demand forecast, safety stock, EOQ, reorder point, turnover) and writes 16 metrics to 13 CSV files. It cannot read real data without code changes.

It is one pandas module, `inventory_optimization.py`, with a unittest suite and a Dockerfile that runs it with `data/` mounted. At 98e48fb the 36 tests pass and a run works on Python 3.8, 3.11, 3.14 and 3.15; there is no CI yet and nothing is deployed. The top three risks:

1. Several metrics are wrong: the holiday uplift is never applied, the stock-out risk flag and the urgency levels are reversed, and total profit uses one day's sales. The tests check columns and ranges only, so they pass.
2. The Docker image runs Python 3.8, past end of life since October 2024, with known advisories in pillow, fonttools and scikit-learn.
3. Stock is a new random number every day, so turnover (about 250 per store) and the other stock-based metrics are noise.

Run it with Docker, or with Python 3.11 or newer, as described in the [README](../README.md). [Detailed analysis](PROJECT_ANALYSIS_DETAILED.md).
