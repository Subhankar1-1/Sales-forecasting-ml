# Sales Forecasting Using Machine Learning

A time-series forecasting project comparing three approaches — Moving Average, ARIMA, and Prophet — to predict daily sales.

## Overview
This project builds and evaluates forecasting models on sales data, comparing their accuracy on a held-out test period (Sep 2025 – Jan 2026).

## Models Compared
| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Prophet | 45.47 | 89.08 | 4.41% |
| Moving Average | 63.86 | 109.50 | 5.97% |
| ARIMA | 70.03 | 115.68 | 6.54% |

**Winner: Prophet** — lowest error across all three metrics, and visibly better at capturing weekly/seasonal patterns in the actual vs predicted plot.

## Data
Synthetic sales data was used for this project (not real business data), generated to realistically simulate daily sales with seasonality.

## Project Structure
- `Sales_Forecasting_Using_Machine_Learning.ipynb` — full notebook: data loading, cleaning, model training, evaluation, visualization
- `sales_data_raw.csv` / `sales_data_clean.csv` — input data
- `Prophet_model.pkl` — pickled best-performing model, ready for inference without retraining

## Key Takeaways
- Prophet outperformed ARIMA and Moving Average, especially in capturing weekly seasonality
- Simpler models (Moving Average, ARIMA) tended to flatten predictions, missing sales fluctuations
- A large outlier spike near year-end was not well captured by any model — worth investigating with additional features (holidays, promotions) in future work

## Next Steps
- Add holiday/event regressors to Prophet
- Retrain periodically as new data arrives
- Track live forecast error to detect pattern drift