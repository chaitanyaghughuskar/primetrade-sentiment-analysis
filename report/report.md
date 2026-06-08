# Bitcoin Market Sentiment vs Trader Performance Analysis

## 1. Introduction

This project analyzes the relationship between Bitcoin market sentiment and trader performance using Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

The primary objective is to understand how different market sentiment conditions influence trader profitability, win rates, and trading behavior. By combining trading activity with sentiment data, we can identify patterns that may help traders make better decisions and improve risk management.

---

## 2. Dataset Overview

Two datasets were used in this analysis:

### Dataset 1: Hyperliquid Historical Trader Data

This dataset contains trade-level information such as:

* Account
* Coin
* Execution Price
* Position Size
* Side (BUY/SELL)
* Direction
* Closed Profit and Loss (PnL)
* Timestamp

### Dataset 2: Bitcoin Fear & Greed Index

This dataset contains daily Bitcoin sentiment information:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

The datasets were merged using the trade date and sentiment date.

---

## 3. Data Cleaning and Preprocessing

The following preprocessing steps were performed:

1. Loaded both datasets using Pandas.
2. Converted Timestamp IST into datetime format.
3. Extracted date information from trade timestamps.
4. Converted Fear & Greed dates into a compatible date format.
5. Merged both datasets on the date column.
6. Created a win indicator where Closed PnL > 0.
7. Checked for missing values after merging.

Only a very small number of records had missing sentiment information, which did not significantly impact the analysis.

---

## 4. Exploratory Data Analysis

Exploratory analysis was conducted to understand trading behavior across different market conditions.

The following metrics were analyzed:

* Overall win rate
* Average profit per trade
* Total profit generated
* Sentiment-wise performance
* Buy vs Sell profitability
* Direction-wise profitability

The analysis focused on identifying patterns between market sentiment and trader outcomes.

---

## 5. Sentiment vs Trader Performance

After merging both datasets, trader performance was analyzed across five sentiment categories:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

The overall trader win rate was:

**41.13%**

Sentiment-wise win rates:

| Sentiment     | Win Rate (%) |
| ------------- | ------------ |
| Extreme Fear  | 37.06        |
| Fear          | 42.08        |
| Neutral       | 39.70        |
| Greed         | 38.48        |
| Extreme Greed | 46.49        |

Average profit per trade:

| Sentiment     | Average PnL |
| ------------- | ----------- |
| Extreme Fear  | 34.54       |
| Fear          | 54.29       |
| Neutral       | 34.31       |
| Greed         | 42.74       |
| Extreme Greed | 67.89       |

Total profit generated:

| Sentiment     | Total PnL |
| ------------- | --------- |
| Extreme Fear  | 739,110   |
| Fear          | 3,357,155 |
| Neutral       | 1,292,921 |
| Greed         | 2,150,129 |
| Extreme Greed | 2,715,171 |

---

## 6. Key Findings

### Finding 1

Extreme Greed achieved the highest trader win rate at **46.49%**.

### Finding 2

Extreme Greed generated the highest average profit per trade at **67.89 USD**.

### Finding 3

Fear periods produced the highest cumulative profit, exceeding **3.35 million USD**.

### Finding 4

Sell-side trades generally performed better during Greed and Extreme Greed market conditions.

### Finding 5

Market sentiment has a measurable impact on trading outcomes, profitability, and trader behavior.

---

## 7. Trading Recommendations

Based on the analysis, the following recommendations can be made:

1. Monitor market sentiment before opening positions.
2. Consider profit-taking strategies during Extreme Greed periods.
3. Pay close attention to Fear periods, as they generated the highest cumulative profits.
4. Use sentiment indicators as an additional signal alongside technical analysis.
5. Incorporate market sentiment into risk management frameworks and trading systems.

---

## 8. Conclusion

This analysis explored the relationship between Bitcoin market sentiment and trader performance using Hyperliquid trading data and the Fear & Greed Index.

The results indicate that market sentiment significantly influences trading outcomes. Extreme Greed periods delivered the highest win rates and average profits, while Fear periods generated the highest overall profit.

These findings suggest that sentiment-aware trading strategies may outperform strategies that rely solely on price action. Incorporating market sentiment into decision-making can help traders improve performance and better manage risk.
