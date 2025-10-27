# Time Series Analysis Basics — Humidity in New Delhi

This repository contains two Jupyter notebooks that explore and model humidity time series data for New Delhi:

- `TSA1.ipynb` — exploratory analysis of humidity, missing-value experiments, seasonal decomposition, and synthetic time series generation.
- `TSA2.ipynb` — deeper time-series diagnostics (ADF, Durbin–Watson, ACF/PACF), frequency analysis (FFT, periodogram), and forecasting experiments with ARIMA / SARIMA / SARIMAX.

Datasets
--------

- `DailyDelhiClimateTrain.csv` — used by `TSA2.ipynb` (contains daily climate variables including humidity and other predictors).
- `train.csv` — used by `TSA1.ipynb` (the notebook reads `train.csv` and uses the `date` and `humidity` columns).

Place both CSV files in the project root (same folder as the notebooks) so the notebooks can load them directly.

High-level overview
-------------------

TSA1.ipynb
- Loads `train.csv` and sets `date` as the index.
- Defines helper plotting functions:
  - `plot_humidity(df, start_year, start_month, num_months)`: plots humidity for a given month range.
  - `plot_hum_multiple(df, df_init, start_year, start_month, num_months)`: compares original series, missing-data version, and three imputation methods (forward-fill, backward-fill, linear interpolation).
  - `plot_seasonal_decomposition(df, column='humidity', model='additive')`: performs seasonal decomposition and plots observed/trend/seasonal/residual.
  - `plot_new_ts(df, column='humidity', model='additive')`: generates a synthetic time series by sampling a new residual series (normal distribution using original residual mean and std) and reconstructing the series; prints MSE and RMSE versus the original.
- Experiments: randomly mask ~15% of rows to simulate missing data and visually compare imputation methods. Finds forward-fill tends to track original better when there are consecutive gaps. Also shows additive vs multiplicative decomposition and reconstructs a synthetic TS using sampled residuals.

TSA2.ipynb
- Loads `DailyDelhiClimateTrain.csv` and sets `date` as the index.
- Performs descriptive statistics and plotting functions such as `plot_column(...)` and `get_meanvar_overtime_column(...)`.
- Runs stationarity and correlation diagnostics:
  - Augmented Dickey-Fuller (ADF) tests with different regression options.
  - Durbin–Watson test on decomposition residuals.
  - ACF and PACF plots to guide AR/MA order selection.
- Frequency-domain analysis: FFT and periodogram to inspect dominant frequencies and seasonality.
- Forecasting experiments:
  - Splits series to train/test (last 30 days as test).
  - Trains ARIMA, SARIMA, and SARIMAX (with exogenous variables `meantemp`, `meanpressure`, `wind_speed`) and reports MAE and RMSE.
  - Plots forecasts vs actual for comparison.

Key findings (as noted in the notebooks)
--------------------------------------
- The humidity time series shows strong seasonal behavior (annual cycles).
- The series is treated as stationary for many of the analyses (ADF tests reported low p-values).
- Forward-fill imputation often matches original spikes better than linear interpolation when there are consecutive missing values.
- Adding exogenous variables (SARIMAX) can improve forecasting performance compared with plain ARIMA/SARIMA in the experiments performed.

Dependencies
------------

The notebooks use the following Python packages (observed from the notebooks):

- numpy
- pandas
- matplotlib
- seaborn
- statsmodels
- scipy
- scikit-learn
- xgboost
- torch (PyTorch) and torch-related utilities (used in TSA1.ipynb imports)
- tensorboard (torch.utils.tensorboard)

Install a minimal set with pip (create and activate a virtual environment first):

```bash
# macOS / zsh example
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib seaborn statsmodels scipy scikit-learn xgboost torch tensorboard
```

Note: PyTorch installation may need to be tailored to your platform/CUDA setup — see https://pytorch.org/get-started/locally/ for exact install commands if you want GPU support.

How to run
----------

1. Ensure both datasets are in the project root: `DailyDelhiClimateTrain.csv` and `train.csv`.
2. Create & activate a virtual environment and install the dependencies (see above).
3. Launch Jupyter Lab or Notebook from the project folder:

```bash
jupyter lab
# or
jupyter notebook
```

4. Open `TSA1.ipynb` or `TSA2.ipynb` and run cells in order. Visualizations will appear inline.

Reproducibility notes
---------------------
- Some operations use randomness (e.g., sampling NaN positions and generating synthetic residuals). The notebooks set random seeds sometimes (e.g., `random_state=42` for sampling rows to remove) but not universally; to get deterministic synthetic-residual runs, set the NumPy random seed before generating new residuals (e.g., `np.random.seed(42)`).
- Long-running model fits (SARIMAX with exogenous variables) may take time depending on CPU/GPU and installed BLAS/LAPACK.
