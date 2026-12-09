# Final model notebooks

These are the final versions of the three forecasting models used in the thesis, cleaned up for readability.
They are based on the notebooks in `good/` (`sarima_final.ipynb`, `prophet_final.ipynb`, `LSTM_final.ipynb`).

All three now use the same setup:

| | SARIMAX | Prophet | LSTM |
| --- | --- | --- | --- |
| Data | hourly | hourly | hourly |
| Training data | before 2022-01-01 | before 2022-01-01 | before 2021-12-18 (validation 2021-12-18 to 2021-12-31) |
| Test period | from 2022-01-01 | from 2022-01-01 | from 2022-01-01 |
| Forecast | whole test period in advance | whole test period in advance | whole test period in advance |

## What changed compared to `good/`

- **LSTM:** the test period is now forecast in advance. Before, each 15-minute value was predicted from the 96 actual values before it. Now the model feeds its own predictions back in, so it never sees actual values from the test period. The split is by date so the test period matches the other two models, and the scaler is fitted on training data only.
- **SARIMAX:** only the version without the stationary transformation is kept (the one that gave the thesis result). Same model and parameters.
- **Prophet:** same model and parameters, except `day_of_year` is no longer a regressor (it jumps from 365 to 1 at the test start and shifted the forecast up by about 1,150 cars). The forecast is made directly for the test timestamps. The cross-validation cell was left out.
- **All:** each notebook prints the mean, median, max and IQR of the target for the training and test data. All three read the same 1-hour CSV, so they are scored on the same timestamps. The LSTM settings are listed as named constants at the top.

The notebooks read the data from `../preprocess/`, like the originals. Run them from this folder.
