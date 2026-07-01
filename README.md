# PrimeTrade.ai Hiring Assessment

# Bitcoin Market Sentiment vs Hyperliquid Trader Performance Analysis

A data analysis project that investigates the relationship between Bitcoin market sentiment (Fear & Greed Index) and Hyperliquid trader performance. By combining historical trading data with market sentiment indicators, this project uncovers patterns in profitability, trading behavior, and market participation to generate actionable business insights.

---

# Project Objective

The primary objectives of this analysis are to:

- Analyze Bitcoin market sentiment using the Fear & Greed Index.
- Study trader profitability across different market conditions.
- Compare BUY and SELL trading activity.
- Identify the most actively traded cryptocurrencies.
- Identify the highest-performing traders.
- Generate business insights and recommendations based on exploratory data analysis.

---

# Datasets Used

## 1. Historical Hyperliquid Trader Data

This dataset contains historical trading records including:

- Account
- Coin
- Execution Price
- Size (Tokens)
- Size (USD)
- Side (BUY / SELL)
- Closed PnL
- Fee
- Timestamp
- Direction
- Start Position

---

## 2. Bitcoin Fear & Greed Index

This dataset contains daily Bitcoin market sentiment including:

- Date
- Fear & Greed Value
- Market Sentiment Classification

---

# Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git
- GitHub

---

# Project Workflow

1. Data Loading
2. Data Quality Assessment
3. Data Cleaning & Preprocessing
4. Date Conversion
5. Dataset Merging
6. Exploratory Data Analysis (EDA)
7. Business Insights
8. Business Recommendations

---

# Exploratory Data Analysis

The notebook includes the following analyses:

- Market Sentiment Distribution
- Trading Activity by Market Sentiment
- Average Closed PnL by Market Sentiment
- Total Closed PnL by Market Sentiment
- BUY vs SELL Trade Analysis
- Top 10 Most Traded Coins
- Top 10 Traders by Closed PnL
- Trade Size vs Closed PnL
- Correlation Heatmap

---

# Visualizations

## Market Sentiment Distribution

![Market Sentiment](images/market_sentiment_distribution.png)

---

## Trading Activity by Market Sentiment

![Trading Activity](images/trading_activity_by_sentiment.png)

---

## Average Closed PnL by Market Sentiment

![Average PnL](images/average_closed_pnl_by_sentiment.png)

---

## Total Closed PnL by Market Sentiment

![Total PnL](images/total_closed_pnl_by_sentiment.png)

---

## BUY vs SELL Trade Count

![Buy Sell](images/buy_sell_trade_count.png)

---

## Top 10 Most Traded Coins

![Coins](images/top_10_most_traded_coins.png)

---

## Top 10 Traders by Closed PnL

![Traders](images/top_10_traders_by_closed_pnl.png)

---

## Trade Size vs Closed PnL

![Scatter Plot](images/trade_size_vs_closed_pnl.png)

---

## Correlation Heatmap

![Heatmap](images/correlation_heatmap.png)

---

# Key Insights

- Fear market sentiment generated the highest cumulative Closed PnL due to increased trading activity.
- Extreme Greed produced the highest average Closed PnL per trade.
- BUY and SELL trades remained relatively balanced across different market sentiments.
- Trading profits were concentrated among a small number of trader accounts.
- A limited number of cryptocurrencies contributed the majority of realized profits.
- Trade size alone was not a strong predictor of profitability.
- Execution Fee showed a strong positive correlation with Trade Size (USD).

---

# Business Recommendations

- Increase trading activity monitoring during Fear markets as they generate the largest cumulative profits.
- Implement sentiment-aware trading strategies to improve decision-making.
- Focus portfolio analysis on high-performing cryptocurrencies.
- Monitor trader performance regularly to identify consistent outperformers.
- Incorporate market sentiment indicators into risk management frameworks.

---

# Repository Structure

```text
PrimeTrade-Market-Sentiment-Analysis
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── images/
│   ├── average_closed_pnl_by_sentiment.png
│   ├── buy_sell_trade_count.png
│   ├── correlation_heatmap.png
│   ├── market_sentiment_distribution.png
│   ├── top_10_most_traded_coins.png
│   ├── top_10_traders_by_closed_pnl.png
│   ├── total_closed_pnl_by_sentiment.png
│   ├── trade_size_vs_closed_pnl.png
│   └── trading_activity_by_sentiment.png
│
├── notebooks/
│   └── PrimeTrade_Assessment.ipynb
│
├── report/
│   └── PrimeTrade_Market_Sentiment_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# How to Run the Project

## Clone the Repository

```bash
git clone https://github.com/dhruti0531/PrimeTrade-Market-Sentiment-Analysis.git
```

---

## Navigate to the Project Directory

```bash
cd PrimeTrade-Market-Sentiment-Analysis
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Notebook

Open:

```text
notebooks/PrimeTrade_Assessment.ipynb
```

Run all notebook cells sequentially.

---

# Future Improvements

- Build predictive models for trader profitability.
- Perform time-series forecasting on market sentiment.
- Develop interactive dashboards using Plotly or Streamlit.
- Integrate machine learning models for sentiment-aware trading strategies.
- Deploy the project as a web application.

---

# Conclusion

This analysis demonstrates that Bitcoin market sentiment significantly influences trading behavior and profitability. While Fear periods generated the highest cumulative realized profits due to greater trading participation, Extreme Greed delivered the highest average profit per trade. These findings provide valuable insights that can support better trading strategies, portfolio management, and risk assessment.

---

# Author

**Dhruti Mehta**

PrimeTrade.ai Hiring Assessment – Data Science Internship