# FUTURE_ML_01 — Sales & Demand Forecasting for Businesses

## Overview
Built a time-series demand forecasting pipeline using `demand_forecasting_data.csv` (35,000 rows, 2019–2021, 5 products: `P001`–`P005`).

## Approach
- Cleaned missing `Marketing_Campaign` values (`"None"`) and aggregated to daily product-level records (`5,466` rows).
- Engineered past-only lag (`1, 7, 14, 30`), rolling mean (`7, 30`), and calendar features (`DayOfWeek`, `Month`, `DayOfYear`, `Is_Weekend`) per product to prevent leakage.
- Evaluated chronologically: **2019–2020** (train, `3,497` rows) vs. **2021** (test, `1,819` rows).

## Results (2021 Test Set)
| Model | MAE | RMSE | MAPE (%) |
| :--- | ---: | ---: | ---: |
| Naive_Lag_7 | 174,455.06 | 219,415.43 | 98.47% |
| Ridge | 100,985.24 | 129,853.40 | 49.07% |
| RandomForest | 87,140.34 | 112,779.54 | 39.30% |
| **HistGBR** | **76,309.60** | **101,088.84** | **31.42%** |

## Key Takeaway
`HistGradientBoostingRegressor` outperformed the naive baseline, reducing MAPE from **98.47%** to **31.42%**. Evaluation is 1-step-ahead on the 2021 test set rather than recursive multi-month rollout.

## Files
- `Task1.ipynb` — Complete code and outputs
- `task1_forecast_results.csv` — Actual vs. predicted demand for 2021
- `task1_demand_forecast.png` — Monthly forecast comparison chart
