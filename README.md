
# 📈 Stock Analysis & Investment Recommendation

## Overview
A data science project that analyses 6 major stocks (AAPL, TSLA, JPM, JNJ, AMZN, MSFT)
and recommends whether to Buy, Hold, or Sell based on historical data.

## What This Project Does
- Collects 2 years of stock data using yfinance
- Performs Exploratory Data Analysis (EDA)
- Engineers 16 technical indicators (RSI, MACD, Bollinger Bands etc.)
- Trains Random Forest and XGBoost models to predict price direction
- Uses ARIMA for price forecasting
- Generates a final BUY / HOLD / SELL recommendation per stock

## Technologies Used
- Python, Jupyter Notebook
- yfinance, pandas, numpy
- scikit-learn, XGBoost, statsmodels
- matplotlib, seaborn, mplfinance

## How to Run
1. Clone the repository
2. Install requirements: pip install yfinance scikit-learn xgboost statsmodels ta mplfinance
3. Open the .ipynb file in Jupyter Notebook
4. Run all cells top to bottom

## Results
Final recommendations are generated using a composite score combining
6 signals — technical indicators + ML model predictions.
