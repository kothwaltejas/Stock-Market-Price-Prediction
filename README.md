# Stock Market Price Prediction

A simple Streamlit app that predicts stock closing prices using a pre-trained LSTM model.

This repository contains:
- `app.py` - Streamlit application to fetch stock data (via yfinance), prepare it, load a Keras LSTM model, and plot predicted vs actual prices.
- `Stock Predictions Model.keras` - Pre-trained Keras model used by the app (binary/keras model file). Keep this file in the repository root.
- `Stock_Market_Prediction_Model_Creation.ipynb` - Notebook used during model creation and experimentation.

## Features
- Download historical stock data using Yahoo Finance (`yfinance`).
- Compute moving averages (MA50, MA100, MA200) and display plots.
- Prepare the last 100 days of training history and test data for LSTM sequence input.
- Load a pre-trained Keras model and show predicted price vs original price.
- Display model performance metrics (RMSE and MAE).

## Requirements
- Python 3.8+ (tested with 3.8 - 3.11)
- pip

Python packages (install with pip):
- streamlit
- yfinance
- numpy
- pandas
- matplotlib
- scikit-learn
- tensorflow (or `tensorflow-cpu`) / keras

You can install the most common packages with:

```powershell
pip install streamlit yfinance numpy pandas matplotlib scikit-learn tensorflow
```

If you prefer the CPU-only TensorFlow build on a machine without GPU drivers, install `tensorflow-cpu` instead of `tensorflow`.

## Setup
1. Make sure `Stock Predictions Model.keras` is placed next to `app.py` in the repository root.
2. Install the Python packages listed above.

## Running the app (PowerShell)

To launch the Streamlit app from the repository root run:

```powershell
streamlit run app.py
```

This will open a local Streamlit server in your browser. The app's UI allows you to enter a stock ticker (default is `GOOG`) and a date range for fetching historical data.

## How the app works (high level)
- The app fetches historical daily OHLC data for the requested ticker with `yfinance`.
- It visualizes recent closing prices and moving averages (MA50, MA100, MA200).
- The app scales the last 100 days of training data together with the test set using `MinMaxScaler`.
- It creates 100-step sequences for the LSTM input, calls `model.predict`, rescales predictions, and plots predicted vs actual prices.
- Finally, it computes RMSE and MAE and displays them in the UI.

## Notes and caveats
- The app expects the model to accept input shaped like (batch, 100, 1). If you get shape errors, check that the saved model and the preparation code agree on sequence length and number of features.
- `Stock Predictions Model.keras` may be large. If you re-train or replace it, keep the filename or update `app.py` accordingly.
- Yahoo Finance can occasionally throttle requests. If data fails to download, try again after a short wait or reduce request frequency.
- This application is for educational/demo purposes and does not constitute financial advice.

## Troubleshooting
- If you see errors importing tensorflow/keras, ensure the Python environment you're using has TensorFlow installed and is compatible with your OS/Python version.
- If Streamlit complains about ports or fast reloading, try restarting the terminal and running the command again.
- If `yfinance` returns empty dataframes for the given ticker or date range, validate the ticker symbol and choose a wider date range.

## Optional improvements / next steps
- Add a `requirements.txt` and a small script to create a reproducible virtual environment.
- Add a small web form to let users upload their own model file.
- Add unit tests for the data preparation pipeline.

## License
This project is provided as-is for educational use. Add a license file if you plan to publish or share the code more widely.

---

If you'd like, I can also create a `requirements.txt`, add a short CONTRIBUTING guide, or package the app for deployment.
