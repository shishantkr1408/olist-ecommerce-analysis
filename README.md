# Olist E-commerce: Sales and Delivery Performance

## Business Problem
What drives revenue on a Brazilian online marketplace, and are late deliveries linked to lower customer ratings?

## Dashboard
![Dashboard](dashboard.png)

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, CC BY-NC-SA 4.0). It covers about 99,000 orders from 2016 to 2018.

## Tools
- Python (pandas, matplotlib) in Google Colab
- SQL (SQLite)
- Power BI

## Process
1. Checked missing values, duplicates and data types
2. Converted date columns and kept delivered orders (96,470)
3. Aggregated items and reviews per order before joining, to avoid duplicate rows
4. Analysed categories, states and monthly sales using SQL
5. Built an interactive Power BI dashboard with a state filter

## Key Findings
- 6.8% of delivered orders arrived after the estimated date
- Average rating was 4.29 for on-time orders and 2.27 for late orders
- Rating by delay: 3.29 (1-3 days), 2.11 (4-7 days), 1.70 (8+ days)
- Revenue (product price) for Jan-Aug 2018 was about 141% higher than for Jan-Aug 2017
- Health and beauty was the top category, at about R$1.23 million
- Among states with 500+ orders, Maranhao had the highest late rate (17.4%)
- Rio de Janeiro had 12,350 orders with 12.1% late, compared with 4.5% in Sao Paulo

## Recommendations
- Review carriers and delivery estimates in Rio de Janeiro first
- Flag delayed orders early, before the delay grows beyond 3 days

## Limitations
The link between delays and ratings is an association and does not prove cause. Data for 2016 is very limited, so the revenue trend starts in 2017.

## Files
- `Olist_Ecommerce_Analysis.ipynb`: Python and SQL analysis
- `Olist_Dashboard.pbix`: Power BI dashboard
- `dashboard.png`: dashboard screenshot
