# PrimeTrade.ai Hiring Assessment

# Bitcoin Market Sentiment vs Hyperliquid Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and Hyperliquid trader performance by combining historical trading data with the Bitcoin Fear & Greed Index.

The objective is to identify patterns in trader behavior, profitability, and trading activity across different market sentiment conditions, and provide actionable business insights.

---

## Project Objective

- Analyze Bitcoin market sentiment using the Fear & Greed Index.
- Study trader performance under different market conditions.
- Compare Buy and Sell trade profitability.
- Identify the most actively traded cryptocurrencies.
- Analyze top-performing traders.
- Generate business recommendations based on data-driven insights.

---

## Datasets Used

### 1. Historical Hyperliquid Trader Data

Contains trading information including:

- Account
- Coin
- Execution Price
- Size (Tokens & USD)
- Side (Buy/Sell)
- Closed PnL
- Fee
- Timestamp
- Direction
- Start Position

### 2. Bitcoin Fear & Greed Index

Contains:

- Date
- Fear & Greed Value
- Market Sentiment Classification

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git & GitHub

---

## Project Workflow

1. Data Loading
2. Data Quality Assessment
3. Data Cleaning & Preprocessing
4. Date Conversion
5. Dataset Merging
6. Exploratory Data Analysis (EDA)
7. Business Insights
8. Recommendations

---

## Exploratory Data Analysis

The analysis includes:

- Market Sentiment Distribution
- Average Closed PnL by Market Sentiment
- Total Closed PnL by Market Sentiment
- Trading Activity Analysis
- Buy vs Sell Trade Analysis
- Coin-wise Performance Analysis
- Trader Performance Analysis
- Trade Size vs Profitability
- Correlation Analysis

---

## Key Insights

- Trading activity varies across different market sentiment categories.
- Market sentiment influences trader profitability.
- Buy and Sell trades exhibit different profit patterns.
- Certain cryptocurrencies account for a significant share of trading activity.
- Trader performance differs substantially across accounts.
- Trade size shows a relationship with realized profit and loss.

---

## Repository Structure

```
PrimeTrade-Market-Sentiment-Analysis
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── images/
│
├── notebooks/
│   └── PrimeTrade_Assessment.ipynb
│
├── report/
│   └── PrimeTrade_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run

### Clone the repository

```bash
git clone https://github.com/dhruti0531/PrimeTrade-Market-Sentiment-Analysis.git
```

### Navigate to the project

```bash
cd PrimeTrade-Market-Sentiment-Analysis
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the notebook

Open:

```
notebooks/PrimeTrade_Assessment.ipynb
```

Run all cells sequentially.

---

## Future Improvements

- Predictive modeling for trader profitability
- Time-series analysis of market sentiment
- Interactive dashboards using Plotly or Streamlit
- Machine learning models for sentiment-aware trading strategies

---

## Author

**Dhruti Mehta**

PrimeTrade.ai Hiring Assessment – Data Science Internship