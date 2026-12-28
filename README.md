# Retail Sales Performance Dashboard 2023

![Dashboard](images/dashboard.png)

## Project overview
An interactive Power BI dashboard built on top of my SQL Server analysis of 2023 retail sales. It answers one business question: **why did revenue fall in September?**

SQL analysis repo: https://github.com/shivamkumar10516/retail-sales-sql-analysis

## Key finding
- September revenue fell **36.1%** vs August (36,960 to 23,620).
- **Electronics caused about 55%** of that drop.
- Clothing lost buyers but its average order value rose. Electronics and Beauty lost both buyers and basket size.
- Limitation: this is a practice dataset covering one year, so it shows where to look, not a proven cause.

## Dashboard features
- KPI cards: Total Revenue, Transactions, Average Order Value, MoM %
- Monthly revenue trend (September highlighted)
- Revenue by product category
- Category summary table
- Month and category slicers

## Tools
SQL Server, Power BI Desktop, DAX

## Data
Kaggle retail sales dataset (2023). 997 transactions after removing January 2024, which was a partial month.

## Key DAX measures
