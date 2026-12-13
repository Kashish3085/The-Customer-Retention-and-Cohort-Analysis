# Customer Retention and Cohort Analysis

Monthly cohort retention, repeat-purchase rate and RFM segmentation on the Online Retail II dataset, using Python, SQL (SQLite) and Power BI.
## What it does
- Cleans transactions (cancellations, returns, missing customers, duplicates)
- SQL KPIs: customers, orders, revenue, average order value, repeat rate
- Monthly cohort retention with CTEs and a window function (FIRST_VALUE)
- RFM segmentation (Champions, At Risk, New / Promising, Lost)
- Exports CSVs for a Power BI / Tableau dashboard

## Findings
1. 72.4% of customers made repeat purchases, showing strong overall customer retention.
2. Average cohort retention was 21.2% after 1 month, 21.6% after 3 months, and 17.8% after 6 months.
3. Champions represented 34.9% of customers but generated 76.6% of revenue, while Lost customers represented 34.9% of customers and contributed only 6.4% of revenue.