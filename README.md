# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using two datasets:

1. Hyperliquid Historical Trader Data
2. Bitcoin Fear & Greed Index

The objective is to identify how market sentiment influences trading outcomes, profitability, and trader behavior.

---

## Problem Statement

Financial markets are heavily influenced by investor psychology. The Bitcoin Fear & Greed Index provides a daily measure of market sentiment, while Hyperliquid trading data contains detailed trader activity.

This project combines both datasets to answer:

* Does trader performance vary with market sentiment?
* Which sentiment conditions produce the highest profitability?
* Are certain trading behaviors more successful during Fear or Greed periods?
* Can sentiment data be used to improve trading strategies?

---

## Dataset Information

### Hyperliquid Historical Trader Data

Columns include:

* Account
* Coin
* Execution Price
* Size USD
* Side
* Direction
* Closed PnL
* Timestamp IST

### Bitcoin Fear & Greed Index

Columns include:

* Date
* Classification
* Value

Sentiment Categories:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

---

## Methodology

### Data Preprocessing

* Loaded both datasets using Pandas
* Converted timestamps into datetime format
* Extracted trading dates
* Standardized sentiment dates
* Merged datasets using the date column
* Created a win/loss indicator based on Closed PnL

### Analysis Performed

* Overall Win Rate Analysis
* Sentiment-wise Win Rate
* Average Profit Analysis
* Total Profit Analysis
* Buy vs Sell Performance
* Direction-wise Profitability
* Market Sentiment Comparison

---

## Key Results

### Overall Win Rate

41.13%

### Sentiment-wise Win Rate

| Sentiment     | Win Rate (%) |
| ------------- | ------------ |
| Extreme Fear  | 37.06        |
| Fear          | 42.08        |
| Neutral       | 39.70        |
| Greed         | 38.48        |
| Extreme Greed | 46.49        |

### Average Profit Per Trade

| Sentiment     | Average PnL |
| ------------- | ----------- |
| Extreme Fear  | 34.54       |
| Fear          | 54.29       |
| Neutral       | 34.31       |
| Greed         | 42.74       |
| Extreme Greed | 67.89       |

### Major Findings

* Extreme Greed produced the highest win rate.
* Extreme Greed generated the highest average profit per trade.
* Fear periods generated the highest cumulative profit.
* Sell-side trades performed strongly during Greed and Extreme Greed conditions.
* Market sentiment significantly impacts trading outcomes.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook
* GitHub

---

## Repository Structure

```text
primetrade-sentiment-analysis
│
├── data
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── notebook
│   └── analysis.ipynb
│
├── report
│   └── report.md
│
└── README.md
```

---

## Conclusion

The analysis demonstrates a strong relationship between Bitcoin market sentiment and trader performance.

Extreme Greed periods achieved the highest win rate and average profitability, while Fear periods generated the highest cumulative profit. These findings suggest that incorporating sentiment indicators into trading strategies can improve decision-making and risk management.
