# Trader Sentiment & Behavior Analysis - Submission

## 1. Methodology (Part A)
- **Data Alignment:** Cleaned and merged **211,224 trade records** with daily Fear & Greed sentiment index data.
- **Optimization:** Utilized `dt.normalize()` and deduplicated sentiment dates to prevent memory errors and ensure 1:1 daily alignment.
- **Data Note:** The `historical_data.csv` file exceeds GitHub's 25MB web upload limit. All analysis was performed locally on the full dataset; results and visualizations are preserved in the `.ipynb` file.

## 2. Key Insights (Part B)
- **Sentiment Resilience:** During "Fear" sentiment, **Aggressive Infrequent** traders proved most resilient with a **42.9% win rate**.
- **The "Quality over Quantity" Segment:** Conservative Infrequent traders have the lowest win rate (34%) but capture the **highest Average PnL (99.06)**, indicating they wait for large market moves.
- **Risk Behavior:** Aggressive Frequent traders represent the largest segment (95,168 trades), maintaining a solid 42.2% win rate despite high volatility.

## 3. Actionable Strategy (Part C)
- **Rule 1 (Capital Preservation):** During Fear cycles, cap leverage at 5x for "Frequent" segments to reduce cumulative drawdown, as their high volume increases exposure to volatility.
- **Rule 2 (Optimization):** Provide "Conservative Infrequent" traders with better entry signals during Fear days to improve their baseline 34% win rate, leveraging their ability to hold for high-PnL exits.

## 4. How to Run
1. Ensure `fear_greed_index.csv` is present. 
2. Due to size limits, the `historical_data.csv` is omitted from the repo, but the notebook `trader_sentiment_analysis.ipynb` contains the **pre-rendered outputs and charts** for evaluation.
