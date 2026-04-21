# 📊 Trader Performance vs Market Sentiment Analysis

## 🔍 Objective

This project analyzes how market sentiment (Fear vs Greed) influences trader behavior and performance using historical trading data. The goal is to uncover patterns that can help design more effective and adaptive trading strategies.

---

## 📂 Datasets Used

### 1. Fear & Greed Index

* Columns: Date, Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)
* Represents overall market sentiment

### 2. Historical Trading Data

* Fields include: Account, Execution Price, Size USD, Side (Buy/Sell), Timestamp, Closed PnL
* Represents trader-level activity and performance

---

## ⚙️ Methodology

### Data Preparation

* Converted timestamps into daily format
* Merged trading data with sentiment data using date
* Created a win/loss indicator based on PnL

### Analysis Performed

* **Performance Metrics:** Average PnL, Win Rate
* **Behavioral Metrics:** Trade Count, Position Size, Long/Short distribution
* **Segmentation:** Frequent vs Infrequent traders

### Visualization

* PnL distribution across sentiment categories
* Trading activity comparison

---

## 📈 Key Insights

* Trader performance varies significantly across different sentiment conditions
* **Extreme Greed** shows the highest profitability and win rate
* **Extreme Fear** results in the weakest performance and lowest success rate
* Trading activity is highest during **Fear and Greed**, indicating strong market participation
* Traders take **larger positions during Fear**, suggesting attempts to capture reversals
* **Frequent traders outperform infrequent traders**, showing better adaptability
* Infrequent traders exhibit inconsistent performance and higher losses during Greed

---

## 💡 Strategy Recommendations

* **During Fear periods:**

  * Reduce position size
  * Focus on selective, high-confidence trades

* **During Greed periods:**

  * Limit trade frequency
  * Cap exposure to avoid volatility losses

* **For traders:**

  * Avoid emotional decision-making
  * Adapt strategies dynamically based on sentiment

---

## 🧠 Conclusion

Market sentiment plays a crucial role in shaping trading behavior and outcomes.
Greed drives aggressive participation, while Fear leads to cautious decision-making.

A sentiment-aware trading approach can significantly improve consistency, risk management, and profitability.

---

## 📁 Project Structure

```plaintext
trader-sentiment-analysis/
│
├── Trader_Performance_vs_Sentiment_Analysis.ipynb
├── README.md
│
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
```

---

## 🚀 How to Run

1. Clone or download the repository
2. Ensure dataset files are placed inside the `data/` folder
3. Open the notebook in Jupyter or Google Colab
4. Run all cells sequentially

---

## 📌 Notes

* This analysis focuses on behavioral insights rather than predictive modeling
* Results are based on historical data and may vary in live trading scenarios

---

## 👨‍💻 Author

**Soham Satkur**
