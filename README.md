# Sales Insights Dashboard (Power BI + SQL)

> **Project type:** practice / portfolio case study built on a provided business scenario and dataset for a computer hardware company. It is not client work.

## Business problem

A computer hardware business is selling in a fast-changing market. The sales director wants a clear, interactive view of sales performance so that inventory, pricing and promotion decisions are based on data instead of guesswork.

## What I did

1. **Explored and cleaned the data in SQL.** Queried the tables to find missing values, duplicates and other errors, then removed duplicates and handled missing values.
2. **Standardized currency.** Added a normalized amount column so revenue in different currencies can be compared on one scale.
3. **Built an interactive Power BI dashboard** on the cleaned data.

## Dashboard

![Dashboard overview](Screenshots/dashboard-overview.png)

![Top customer filter](Screenshots/dashboard-top-customer-filter.png)

The dashboard covers:

- Revenue by market
- Sales quantity by market
- Top 5 products by revenue
- Top 5 customers by revenue
- Revenue trends by year

## Key findings

> Fill these in from your dashboard before sharing this repo. Recruiters look for specific numbers.

- Highest-revenue market: **[add market and revenue]**
- Top product by revenue: **[add product]**
- Top customer by revenue: **[add customer and share of total revenue]**
- Year-on-year trend: **[add what changed and by how much]**

## Repository contents

| File | Description |
| --- | --- |
| `sales insight interactive dashboard.pbix` | The Power BI dashboard (open in Power BI Desktop) |
| `db_dump.sql` | SQL dump of the source database |
| `Screenshots/` | Images of the finished dashboard |

## How to explore it

1. Restore `db_dump.sql` into a SQL database (optional, only needed to re-run the queries).
2. Open the `.pbix` file in Power BI Desktop and use the filters to switch between markets, customers and years.

## Tools

Power BI, SQL, Git/GitHub

## Limitations and next steps

- The dashboard runs on a static database dump, so it is not a live, real-time feed.
- Next: add the cleaning queries as a separate `.sql` file and a short written summary of the recommendations for the sales director.
