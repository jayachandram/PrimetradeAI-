# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview
This project analyses the relationship between **Bitcoin market sentiment** and **trader performance** using historical trading data and the Bitcoin **Fear & Greed Index**.

The goal is to understand how **market psychology influences trading profitability, risk-taking behaviour, and strategy performance**.

An **interactive analytics dashboard** was built using **Python, Plotly, and Dash** to visualise insights from the data.

---

## Project Objectives

- Analyse the impact of **market sentiment on trading profitability**
- Understand **trader behaviour during different sentiment regimes**
- Visualise **trading performance metrics**
- Build an **interactive data analytics dashboard**

---

## Datasets Used

### 1. Bitcoin Fear & Greed Index Dataset

Represents **market sentiment for Bitcoin** on a daily basis.

#### Columns

| Column | Description |
|------|-------------|
| timestamp | Time of sentiment data |
| value | Sentiment score (0–100) |
| classification | Market sentiment category |
| date | Extracted date |

#### Sentiment Categories

- Extreme Fear  
- Fear  
- Neutral  
- Greed  
- Extreme Greed  

---

### 2. Hyperliquid Historical Trading Dataset

Contains **historical trading activity data**.

#### Columns

| Column | Description |
|------|-------------|
| account | Trader wallet |
| coin | Traded asset |
| execution price | Trade execution price |
| size tokens | Trade size in tokens |
| size USD | Trade value in USD |
| side | Buy / Sell |
| timestamp | Trade execution time |
| start position | Position value |
| closed PnL | Profit or Loss |
| transaction hash | Blockchain reference |
| trade ID | Trade identifier |
| fees | Transaction fees |

---

## Methodology

### Data Preparation

- Loaded datasets using **Pandas**
- Converted timestamps into **datetime format**
- Extracted trading **date**
- Merged trading data with **market sentiment dataset**

---

### Feature Engineering

Created additional analytical features:

- **Win / Loss indicator**
- **Cumulative profit**
- **Rolling average profit**
- **Trade distribution metrics**
- **Sentiment-based performance indicators**

---

## Interactive Dashboard

A **Python interactive dashboard** was created using **Plotly and Dash** to explore insights.

### Key Visualisations

- Profit distribution by market sentiment
- Average profit across sentiment classes
- Buy vs Sell performance analysis
- Trade distribution across sentiment regimes
- Fear & Greed index time-series trend
- Cumulative trading profit curve
- Profit distribution histogram
- Profit density heatmap
- Win-rate by market sentiment
- Rolling average profit analysis

The dashboard allows exploration of **trading behaviour under different market conditions**.

---

## Key Insights

- **Trader profitability varies significantly across sentiment regimes.**
- **Fear markets tend to produce higher average profits.**
- **Greed markets show increased trade size and risk-taking behaviour.**
- **Trader performance consistency differs across sentiment cycles.**
- **Market psychology strongly influences trading decisions.**

---

## Tech Stack

| Category | Tools |
|------|------|
| Programming | Python |
| Data Processing | Pandas |
| Visualisation | Plotly |
| Dashboard | Dash |
| Analysis | Jupyter Notebook |

---

## Installation

Clone the repository:

```bash
git clone https://github.com/jayachandram/PrimetradeAI-.git
