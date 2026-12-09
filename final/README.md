# Final model notebooks

These are the final versions of the three forecasting models used in the thesis, cleaned up for readability.
They are based on the notebooks in `good/` (`sarima_final.ipynb`, `prophet_final.ipynb`, `LSTM_final.ipynb`).

All three use the same setup:

| | SARIMAX | Prophet | LSTM |
| --- | --- | --- | --- |
| Data | hourly | hourly | hourly |
| Training data (choosing settings) | before 2021-12-18 | before 2021-12-18 | before 2021-12-18 |
| Validation data | 2021-12-18 to 2021-12-31, to choose the order | 2021-12-18 to 2021-12-31, to choose the prior scales | 2021-12-18 to 2021-12-31, for early stopping |
| Final training data | before 2022-01-01 | before 2022-01-01 | before 2021-12-18 |
| Test period | 2022-01-01 00:00 to 2022-01-14 23:00 (336 hours) | same | same |
| Forecast | whole test period in advance | whole test period in advance | whole test period in advance (recursive) |
| Metrics | MAE, RMSE | MAE, RMSE | MAE, RMSE (mean ± std over 5 seeds) |

## What changed compared to `good/`

- **All:** same hourly CSV and test period. `is_holiday` is recomputed with the corrected holiday list (All Saints' Day on 2021-11-06, Christmas Eve added). Negative predictions are set to 0. Each notebook prints the mean, median, max and IQR of the target.
- **SARIMAX:** the version without the stationary transformation. `day_of_year`, `weekday` and `hour` are replaced by weekly Fourier terms, because the seasonal part (period 24) only covers the daily pattern. The order is chosen on the validation period, and the optimiser runs up to 200 iterations so it can converge.
- **Prophet:** `day_of_year` is no longer a regressor (it jumps from 365 to 1 at the test start). The prior scales are chosen on the validation period.
- **LSTM:** the test period is forecast in advance by feeding the model's own predictions back in, instead of predicting each step from actual values. The scaler is fitted on training data only, `day_of_year` is no longer an input, and the model is trained with 5 seeds.

The notebooks read the data from `../preprocess/`, like the originals. Run them from this folder.
