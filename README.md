# Indian Stock Market Analysis and Prediction (NSE)

End-to-end data science project on 15 large-cap NSE stocks: data collection with yfinance, feature engineering, a SQLite database layer, exploratory analysis, and machine learning models for next-day price and direction, with exports for Power BI.

**Stocks:** RELIANCE, TCS, HDFCBANK, INFY, ICICIBANK, HINDUNILVR, SBIN, ITC, BHARTIARTL, LT, TATAMOTORS, AXISBANK, BAJFINANCE, M&M, ADANIPORTS
**Period:** Sep 2022 – Sep 2025 (741 trading days per stock, 11,115 rows)

## Pipeline

Run the notebooks in this order:

| Notebook | What it does | Output |
|---|---|---|
| `data_collection.ipynb` | Downloads daily OHLCV data from Yahoo Finance and appends the latest session | `raw_stock_data.csv` |
| `data_preprocessing_feature_engineering.ipynb` | Daily returns, 20/50-day moving averages, volume change, cleaning | `enhanced_stock_data.csv` |
| `database_sql_integration.ipynb` | Loads data into SQLite, adds 20-day rolling volatility, runs SQL summaries | `stock_data.db` |
| `eda.ipynb` | Summary statistics, missing values, correlations | — |
| `visualization.ipynb` | Price trends, moving averages, return distributions, volatility, monthly aggregates | charts |
| `modeling.ipynb` | Next-day close (regression) and up/down (classification) models | `full_stock_data_with_ml_for_powerbi.csv` |

`main.ipynb` is the original all-in-one version that the modular notebooks were split out from. `stock_prices.csv` holds a longer daily price history for the same stocks (Jan 2020 – Sep 2025). The fundamentals files (`stock_ratios.csv`, `stock_consensus.csv`, `stock_key_metrics.csv`, `stock_cashflow_metrics.csv`) hold valuation ratios, analyst targets, quarterly revenue/EPS and free cash flow for the Power BI report.

## Results

Models are trained on the earliest 80% of dates and tested on the latest 20% (Feb–Sep 2025), so no future data leaks into training.

**Next-day closing price**

| Model | Test MSE | R² |
|---|---|---|
| Naive baseline (tomorrow = today) | 718 | 0.999 |
| Linear Regression | 803 | 0.999 |
| Random Forest | 1,030 | 0.999 |

**Next-day direction (up / down):** Logistic Regression, 51.0% accuracy on a balanced test set (49.6% up days).

The R² is high for every model, including the baseline, because the best predictor of tomorrow's price is today's price. Neither model beats the naive baseline, and the direction classifier is close to chance. That matches the weak-form efficient market idea: price and volume history alone has very little predictive signal, so that's the honest result, not a bug.

**Risk (from SQL):** average 20-day volatility across the 15 stocks is 1.39% per day; ADANIPORTS (2.17%), TATAMOTORS, M&M, BAJFINANCE and INFY are the most volatile.

## Run it

```bash
git clone https://github.com/SanskaarChauhan/Stock_Market_Project_DSML.git
cd Stock_Market_Project_DSML
python -m venv stockenv && source stockenv/bin/activate   # Windows: stockenv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

The CSVs are already in the repo, so every notebook after `data_collection.ipynb` runs offline. Re-running `data_collection.ipynb` fetches fresh data from Yahoo Finance (no API key needed).

## Tech stack

Python · Pandas · NumPy · yfinance · scikit-learn · SQLite / SQLAlchemy · Matplotlib · Seaborn · Jupyter · Power BI

## Next steps

- Walk-forward validation per ticker instead of a single split
- Predict returns instead of price levels, and add technical indicators (RSI, MACD) and market-wide features (NIFTY 50, INR/USD)
- Measure a simple strategy's returns after transaction costs, rather than accuracy alone

*For learning purposes only, not financial advice.*
