# Task 7 – Time Series Analysis

## Problem Statement:
Stock prices change over time and contain hidden patterns such as trends, seasonality, and volatility. The goal is to analyze a stock price dataset to extract these patterns and summarize key insights.

## Dataset:
- **Name:** Stock Price Dataset
- **Source:** Kaggle
- **Key Columns:** date, last_value (closing price), change_prev_close_percentage

## Approach:
- Plotted full closing price trend over time
- Calculated 30-day and 90-day moving averages to smooth noise
- Applied seasonal decomposition (additive model) using statsmodels to separate trend, seasonal, and residual components
- Plotted daily percentage change to visualize volatility
- Aggregated monthly average prices for a macro view

## Results:
- A clear long-term upward trend was identified in the stock price
- Seasonal patterns were detected through decomposition
- Volatility spikes were visible in certain periods via the daily % change chart
- Monthly aggregation highlighted the strongest and weakest performing periods
