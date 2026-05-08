# Hyperliquid Trader Behavior vs Market Sentiment Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader behavior/performance on Hyperliquid.

The objective is to identify how sentiment impacts:

* Trader profitability
* Trading frequency
* Long/short positioning
* Risk-taking behavior
* Estimated leverage usage

The analysis combines Bitcoin Fear & Greed sentiment data with Hyperliquid historical trading data.

---

# Datasets

## 1. Bitcoin Market Sentiment Dataset

Contains:

* Date
* Fear & Greed classification
* Sentiment value

## 2. Hyperliquid Historical Trader Dataset

Contains:

* Account
* Trade size
* Trade direction
* Execution price
* Closed PnL
* Transaction details
* Timestamp

---

# Methodology

## Data Preparation

* Cleaned missing values and duplicates
* Converted timestamps into daily date format
* Merged sentiment and trader datasets on date
* Created engineered features:

  * Win/loss indicator
  * Daily PnL
  * Trade frequency
  * Long/short ratio
  * Estimated leverage proxy

## Analysis Performed

* PnL comparison across Fear vs Greed periods
* Win rate analysis
* Trade frequency analysis
* Long vs short behavior analysis
* Trader segmentation:

  * High vs low leverage
  * Frequent vs infrequent traders
* Correlation analysis

---

# Key Insights

## 1. Greed Periods Increase Risk Appetite

Traders used larger position sizes and higher estimated leverage during Greed conditions.

## 2. Fear Periods Produce Lower Trading Performance

Fear market conditions were associated with lower win rates and more volatile profitability outcomes.

## 3. Market Sentiment Influences Position Direction

Greed periods showed stronger long bias, while Fear periods increased short positioning and defensive behavior.

## 4. Overtrading Reduces Consistency

Frequent traders executed more trades but did not consistently achieve higher profitability.

---

# Strategy Recommendations

## 1. Reduce Risk During Fear Markets

Lower leverage and smaller position sizing may reduce downside risk during Fear conditions.

## 2. Use Momentum-Based Long Strategies During Greed

Bullish sentiment periods favor trend-following and long-biased trading strategies.

## 3. Avoid Excessive Trading Frequency

Selective high-confidence trades may outperform overtrading during highly emotional market conditions.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# How to Run

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Open Notebook

```bash
jupyter notebook
```

Run:
`notebooks/sentiment_analysis.ipynb`

---

# Project Outputs

The notebook generates:

* PnL distribution charts
* Win rate analysis
* Leverage analysis
* Long/short bias visualization
* Correlation heatmaps
* Trader segmentation analysis

---
