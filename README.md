# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project explores the relationship between Bitcoin market sentiment and trader performance using Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

The objective is to identify how market psychology affects trading profitability, win rates, and trading behavior. By combining sentiment data with real trading activity, the analysis uncovers patterns that can help traders make more informed decisions.

---

## Problem Statement

Financial markets are strongly influenced by investor emotions. The Bitcoin Fear & Greed Index captures overall market sentiment, while Hyperliquid trading data records actual trader activity.

This project investigates:

* How trader profitability changes under different market sentiments.
* Whether Fear or Greed conditions lead to better trading outcomes.
* The relationship between sentiment and trading performance.
* Actionable insights that can support smarter trading strategies.

---

## Datasets Used

### 1. Hyperliquid Historical Trader Data

The dataset contains detailed trading activity including:

* Account
* Coin
* Execution Price
* Size USD
* Side (BUY / SELL)
* Direction
* Closed PnL
* Timestamp IST

### 2. Bitcoin Fear & Greed Index

The dataset contains daily Bitcoin market sentiment:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded both datasets using Pandas.
2. Converted trade timestamps into datetime format.
3. Extracted date information from trading records.
4. Standardized sentiment dates.
5. Merged both datasets using the date column.
6. Created a win indicator based on positive Closed PnL.
7. Checked merged data for missing values.

---

## Analysis Performed

The following analyses were conducted:

* Overall Win Rate Analysis
* Sentiment-wise Win Rate Analysis
* Average Profit Analysis
* Total Profit Analysis
* Buy vs Sell Performance Analysis
* Direction-wise Profitability Analysis
* Market Sentiment Comparison

---

## Key Results

### Overall Win Rate

**41.13%**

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

### Total Profit Generated

| Sentiment     | Total PnL |
| ------------- | --------- |
| Extreme Fear  | 739,110   |
| Fear          | 3,357,155 |
| Neutral       | 1,292,921 |
| Greed         | 2,150,129 |
| Extreme Greed | 2,715,171 |

---

## Visualization

![Average Profit by Market Sentiment](images/avg_profit_sentiment.png)

### Insight

The visualization demonstrates that trader profitability varies significantly across market sentiment conditions.

Extreme Greed generated the highest average profit per trade, followed by Fear. Neutral and Extreme Fear periods produced comparatively lower profitability.

This indicates that market sentiment is an important factor influencing trader performance.

---

## Key Findings

### Finding 1

Extreme Greed achieved the highest win rate (**46.49%**).

### Finding 2

Extreme Greed generated the highest average profit per trade (**67.89 USD**).

### Finding 3

Fear periods generated the highest cumulative profit (**3.36 Million USD**).

### Finding 4

Sell-side trades generally performed better during Greed and Extreme Greed conditions.

### Finding 5

Market sentiment has a measurable impact on trading outcomes and trader behavior.

---

## Trading Recommendations

Based on the analysis:

* Monitor sentiment indicators before entering trades.
* Consider profit-taking opportunities during Extreme Greed conditions.
* Watch Fear periods carefully, as they generated the highest cumulative profits.
* Combine sentiment analysis with technical indicators.
* Incorporate sentiment metrics into trading and risk management systems.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook
* Git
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
├── images
│   └── avg_profit_sentiment.png
│
└── README.md
```

---

## Conclusion

This analysis demonstrates a clear relationship between Bitcoin market sentiment and trader performance.

Extreme Greed periods produced the highest win rates and average profitability, while Fear periods generated the highest cumulative profits.

The findings suggest that incorporating market sentiment into trading strategies can improve decision-making, enhance risk management, and support more effective trading outcomes.
