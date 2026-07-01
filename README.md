# Bitcoin Market Sentiment vs Hyperliquid Trader Performance

AI Internship assignment - checking if Bitcoin market sentiment (Fear & Greed Index) links up
with how Hyperliquid traders actually perform.

## Project Overview

Given two CSV files: a raw trade log from Hyperliquid and the daily Fear & Greed Index. I merged
them by date, built a few trading features, and checked how win rate, profit, and volume change
across sentiment phases (Extreme Fear, Fear, Neutral, Greed, Extreme Greed). Also tried a simple
ML model to see if sentiment helps predict a winning trade.

## Dataset

Both files sit in `data/`, nothing else was used:

1. **historical_data.csv** - 211,224 Hyperliquid trades (account, coin, price, size, side, PnL, fee)
2. **fear_greed_index.csv** - daily Fear & Greed score and label, 2018-2025

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (Logistic Regression + Random Forest).

## Steps Performed

1. **Cleaning** - missing values, duplicates, timestamp fix, quick outlier check.
2. **Merging** - joined trades with sentiment on trade date (inner join).
3. **Feature Engineering** - Win/Loss, Profit or Loss, Profit Percentage, Trade Size Category,
   Trading Hour, Trading Day, Month, Sentiment Label, Daily Profit.
   (Leverage Category was requested too, but there's no leverage/margin column, so I skipped it
   instead of guessing - explained in the notebook.)
4. **EDA** - profit/loss by sentiment, win rate, trade count, volume, buy/sell split, coin-wise
   and account-wise performance, correlation, monthly/daily trends.
5. **Visualization** - 15 charts (bar, line, histogram, scatter, box, heatmap, pie).
6. **ML (optional)** - Logistic Regression vs Random Forest for Win/Loss prediction. Random
   Forest beat the baseline slightly, sentiment score came out as top feature.

## Key Findings

- Best profit and win rate during Extreme Greed.
- Most trading activity during Fear, though it's not the best-performing phase.
- Sentiment doesn't correlate strongly with profit directly, but is the most useful feature in
  the ML model.
- A handful of accounts and coins (HYPE, BTC, "@107") dominate the dataset.

More detail in the notebook and `insights_summary.txt`.

## Folder Structure

```
Bitcoin_Trader_Sentiment_Project/
├── data/
├── notebook/
├── images/
├── report/
├── README.md
├── requirements.txt
└── insights_summary.txt
```

## How to Run

1. `pip install -r requirements.txt`
2. Open `notebook/Bitcoin_Sentiment_Trading_Analysis.ipynb`.
3. Run all cells top to bottom, from inside `notebook/` (so paths to `data/` and `images/` work).

## Note

Biggest learning: the leverage feature I was asked to build wasn't possible with the columns
given. Better to say that clearly than fake a number.
