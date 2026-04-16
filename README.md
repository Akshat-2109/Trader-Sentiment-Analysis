# 📊 Trader Performance vs Market Sentiment Analysis

## 📌 Overview

This project analyzes how market sentiment (Fear vs Greed) impacts trader behavior and performance on Hyperliquid. The goal is to identify patterns that can help design better trading strategies.

---

## 📂 Dataset

The analysis uses two datasets:

1. **Market Sentiment Data**

   * Contains daily Fear/Greed classification

2. **Historical Trader Data**

   * Includes trade-level details such as PnL, trade size, side, and timestamp

---

## ⚙️ Methodology

* Cleaned and preprocessed both datasets
* Converted timestamps to daily level
* Merged datasets on date
* Created key metrics:

  * Profit/Loss (PnL)
  * Win rate
  * Trade size
  * Trade frequency
* Performed analysis based on market sentiment
* Segmented traders for deeper insights

---

## 📊 Key Insights

* Traders take larger positions during Greed phases, indicating higher risk-taking
* Trading activity increases during Greed, suggesting overtrading behavior
* Fear phases show reduced activity and more stable outcomes
* Frequent traders tend to underperform during volatile sentiment
* Larger trade sizes lead to higher PnL variability

---

## 💡 Strategy Recommendations

* Limit trade size during Greed phases to control risk
* Avoid overtrading during high market activity
* Focus on high-confidence trades during Fear phases
* Reduce trading frequency in volatile conditions

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:

```
pip install -r requirements.txt
```

3. Open the notebook:

```
notebooks/analysis.ipynb
```

4. Run all cells

---

## 📁 Project Structure

```
Trader-Sentiment-Analysis/
│
├── data/
│   ├── fear_greed_index.csv
│   ├── historical_data.csv
├── notebooks/
│   └── analysis.ipynb
│
├── README.md
├── summary.md
└── requirements.txt
```

---

## ✅ Conclusion

Market sentiment plays a key role in influencing trader behavior. Greed leads to aggressive trading, while Fear encourages cautious strategies. These insights can help improve trading decisions and risk management.
