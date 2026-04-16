## Trader Performance vs Market Sentiment Analysis

### Objective

The objective of this analysis is to examine how market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid. The goal is to identify patterns that can inform more effective and risk-aware trading strategies.

---

### Methodology

* Cleaned and preprocessed two datasets: market sentiment data and historical trader data.
* Converted timestamps to a daily level and merged both datasets on the date column.
* Engineered key features such as profit/loss (PnL), win rate, trade size, and trading frequency.
* Performed comparative analysis across different sentiment phases (Fear vs Greed).
* Segmented traders based on behavior (frequent vs casual, high vs low trade size) to uncover deeper insights.

---

### Key Insights

1. **Increased Risk-Taking in Greed Phases**
   Average trade size is significantly higher during Greed periods, indicating that traders take on more risk when market sentiment is optimistic.

2. **Higher Trading Activity During Greed**
   Trade frequency increases during Greed phases, reflecting higher market participation and possible overtrading behavior.

3. **Cautious Behavior in Fear Phases**
   Fear periods show reduced trading activity and relatively more stable PnL outcomes, suggesting disciplined and risk-averse behavior.

4. **Impact of Trader Type**
   Frequent traders tend to have lower win rates during volatile sentiment conditions, indicating that overtrading negatively impacts performance.

5. **Risk Exposure and PnL Variability**
   Traders with larger position sizes exhibit higher PnL fluctuations, highlighting the trade-off between risk and reward.

---

### Strategy Recommendations

1. **Risk Management in Greed Phases**

   * Limit trade size to avoid excessive exposure
   * Avoid overtrading despite increased market activity

2. **Conservative Approach in Fear Phases**

   * Focus on fewer, high-confidence trades
   * Maintain lower position sizes to reduce volatility impact

3. **Trader-Specific Adjustments**

   * Frequent traders should reduce trading frequency during volatile conditions
   * High-risk traders should cap position sizes to control drawdowns

---

### Conclusion

Market sentiment plays a crucial role in shaping trader behavior. Greed leads to aggressive trading and increased risk-taking, while Fear encourages more cautious and stable trading patterns. Leveraging these insights can help design more disciplined and adaptive trading strategies.
