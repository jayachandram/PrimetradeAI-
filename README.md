# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project analyses the relationship between Bitcoin market sentiment and trader performance using two datasets:

1. Bitcoin Fear & Greed Index (market sentiment indicator)
2. Hyperliquid historical trader data

The objective is to explore whether market sentiment influences trader behaviour, profitability, and trading risk.

---

## Datasets Used

### 1. Fear & Greed Index Dataset

Contains daily Bitcoin market sentiment.

Columns:

* timestamp
* value (0–100 sentiment score)
* classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)
* date

### 2. Hyperliquid Historical Trading Dataset

Contains executed trades with information such as:

* account
* coin
* execution price
* size tokens
* size USD
* side (buy/sell)
* timestamp
* start position
* closed PnL
* transaction hash
* trade ID
* fees

---

## Methodology

### Data Preparation

* Loaded both datasets using Python (Pandas)
* Converted timestamps to datetime format
* Extracted trade date
* Merged trading data with market sentiment using date

### Feature Engineering

Created additional analytical features:

* win/loss indicator
* profit ratio
* trade value

### Exploratory Data Analysis

Performed analysis including:

* sentiment distribution
* profit distribution across sentiment classes
* buy vs sell performance
* trade size behaviour
* sentiment score vs profit correlation
* time-series analysis of trading profits

---

## Visualisation & Dashboard

A Power BI dashboard was built to present insights interactively.

Key visuals include:

* sentiment distribution
* profit by sentiment classification
* buy vs sell profitability
* trade size behaviour across sentiment conditions
* fear–greed score vs profit scatter plot
* daily profit trends

---

## Key Insights

* Trader profitability varies across sentiment regimes.
* Fear markets show higher average profitability compared to extreme greed periods.
* Trade sizes tend to increase during greed conditions, suggesting increased risk-taking behaviour.
* Certain traders consistently outperform across different sentiment environments.

---

## Tools Used

Python
Pandas
Matplotlib / Seaborn
Power BI

---

## Files Included

* `analysis.ipynb` – data cleaning, analysis and visualisation
* `dashboard.pbix` – Power BI interactive dashboard
* `README.md` – project documentation
* `Resume.pdf` – candidate resume

---

## Author

Mandapaka Jaya Chandra
B.Tech Student – Data Science & AI Enthusiast
