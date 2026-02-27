# Trader Performance vs Market Sentiment Analysis

## 📌 Project Overview
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts trader behavior and performance on Hyperliquid.

The goal is to identify behavioral changes and extract actionable trading strategies.

---

## ⚙️ Methodology

1. Data Cleaning & Preparation
   - Converted timestamps to daily format
   - Merged trader data with sentiment index
   - Created daily trader-level metrics:
     - Daily PnL
     - Win rate
     - Trade frequency
     - Average trade size

2. Regime-Based Analysis
   - Compared performance across:
     - Fear
     - Extreme Fear
     - Greed
     - Extreme Greed
     - Neutral

3. Behavioral Segmentation
   - Frequent vs Infrequent traders
   - Consistent vs Inconsistent performers

---

## 📊 Key Insights

- Average PnL varies significantly across sentiment regimes.
- Win rates improve during Extreme Greed periods.
- Trade frequency increases during volatile sentiment regimes.
- Trader behavior adapts depending on market mood.

---

## 🚀 Strategy Recommendations

1. During Extreme Fear:
   - Focus on high-frequency traders due to volatility-driven opportunities.

2. During Greed:
   - Avoid overtrading as average profitability declines.
   - Apply stricter risk management rules.

---

## 🛠 Tools Used
- Python
- Pandas
- Matplotlib
- Google Colab

---

## ▶ How to Run

1. Download the notebook.
2. Open in Google Colab or Jupyter Notebook.
3. Upload required CSV datasets.
4. Run all cells sequentially.

---

## 👩‍💻 Author
Ashika
