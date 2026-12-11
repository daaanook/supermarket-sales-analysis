# Supermarket Sales Analysis (Python, pandas)

Final project for a data analytics course: an exploratory analysis of 1,000 supermarket receipts over three months (January–March).

Notebook: `supermarket_sales_analysis.ipynb` (comments and conclusions are in Ukrainian)

## Dataset

Supermarket Sales from Kaggle: https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales
The data has 1,000 rows and 17 columns: branch, city, customer type, gender, product line, unit price, quantity, sales, date, payment method, gross income, rating, and others.

## What I did

1. **Data overview.** I used shape, info, describe and nunique, and set the business questions for the analysis.
2. **Cleaning.** I checked for missing values and duplicates, converted data types, and found outliers with the 1.5×IQR rule (9 outliers, all of them large orders of 10 items).
3. **Feature engineering.** I added an order size class (def + apply), profit per item (vectorised arithmetic), and year, month and weekday (.dt).
4. **KPIs and statistics.** I calculated total and average sales, mean vs median, standard deviation, coefficient of variation, month-over-month change (pct_change), correlations and a Pareto analysis (cumsum).
5. **Grouping.** I used groupby, agg, named aggregation, unstack, pivot_table with margins, .loc filters with several conditions, and nlargest/nsmallest.
6. **Visualisation.** I made 6 charts with matplotlib, seaborn and plotly: bar charts, a histogram, a heatmap, a line chart and a pie chart.
7. **Conclusions.** The notebook ends with insights, recommendations and limitations.

## Key findings

- Total revenue was 322,967. The average receipt was 323, but the median was 254: a few large orders pull the mean up (CV 76%).
- Revenue fell 16.4% from January to February and grew 12.6% in March.
- Saturday is the strongest day and Monday the weakest.
- Quantity matters more for revenue than unit price (correlation 0.71 vs 0.63). Customer rating is not related to the receipt size (−0.04).
- Members bring 58.7% of revenue.
- Women spend more in 5 of 6 product lines.
- Naypyitaw has the highest revenue. Yangon and Mandalay are almost equal.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, plotly, Google Colab
