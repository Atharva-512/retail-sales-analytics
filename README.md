# Retail Sales Analytics & Business Intelligence Platform

> End-to-end sales analytics solution — SQL · Python · Power BI · Excel

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-MySQL%20%7C%20PostgreSQL-orange?logo=mysql)](https://www.mysql.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)](https://powerbi.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Overview

This project delivers a complete retail analytics platform that analyses **2,000 sales transactions** across **6 product categories**, **5 regions**, and **3 sales channels** for the calendar year 2023. The platform combines SQL-based ETL, Python exploratory analysis, and interactive Power BI dashboards to surface actionable business insights for revenue growth and margin improvement.

**Key business questions answered:**
- Which product categories and regions drive the most revenue and profit?
- How do discounts impact profit margin across categories?
- Are monthly revenue targets being met across all regions?
- What is the revenue contribution of each customer segment?
- Which sales channel delivers the highest average order value?

---

## Project Structure

```
retail-sales-analytics/
│
├── data/                          # Sample datasets (CSV)
│   ├── sales_transactions.csv     # 2,000 transactions (fact table)
│   ├── products.csv               # 30 products across 6 categories
│   ├── customers.csv              # 500 customers with segments
│   └── monthly_targets.csv        # Revenue & profit targets by region
│
├── sql/                           # SQL scripts
│   ├── 01_create_schema.sql       # Schema creation & indexing
│   ├── 02_etl_cleaning.sql        # Data validation & cleaning
│   └── 03_analytics_queries.sql   # Business KPI queries (5 sections)
│
├── notebooks/                     # Python EDA
│   └── 01_EDA_retail_sales.ipynb  # Full exploratory analysis (8 sections)
│
├── powerbi/                       # Power BI assets
│   └── dashboard_guide.md         # DAX measures, page layout, model guide
│
├── reports/                       # Business deliverable
│   └── business_insights_report.md # Findings & recommendations
│
├── screenshots/                   # Dashboard & chart exports
│   ├── powerbi_overview.png
│   ├── powerbi_product_page.png
│   ├── powerbi_regional_page.png
│   ├── monthly_revenue_trend.png
│   ├── category_performance.png
│   ├── regional_analysis.png
│   ├── discount_impact.png
│   └── channel_analysis.png
│
├── requirements.txt
└── .gitignore
```

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Data Storage | CSV (MySQL / PostgreSQL compatible) |
| ETL & Querying | SQL (MySQL syntax) |
| Exploratory Analysis | Python — Pandas, NumPy, Matplotlib, Seaborn |
| BI Dashboard | Power BI Desktop |
| Notebook Environment | Jupyter Notebook |
| Version Control | Git / GitHub |

---

## Dataset Description

| Table | Rows | Description |
|-------|-----:|-------------|
| `sales_transactions` | 2,000 | Transactional fact table with revenue, COGS, profit |
| `products` | 30 | Product master with category, price, supplier |
| `customers` | 500 | Customer dimension with segment, region, age group |
| `monthly_targets` | 60 | Revenue & profit targets per region per month |

**Key columns in `sales_transactions`:**
`transaction_id` · `date` · `customer_id` · `product_id` · `category` · `region` · `channel` · `quantity` · `revenue` · `cogs` · `profit` · `discount_pct`

---

## How to Run

### 1. Clone & Install

```bash
git clone https://github.com/Atharva-512/retail-sales-analytics.git
cd retail-sales-analytics
pip install -r requirements.txt
```

### 2. Run SQL Scripts (MySQL / PostgreSQL)

```bash
# Connect to your database and run in order:
mysql -u root -p your_db < sql/01_create_schema.sql
mysql -u root -p your_db < sql/02_etl_cleaning.sql
mysql -u root -p your_db < sql/03_analytics_queries.sql
```

### 3. Run Python EDA

```bash
cd notebooks
jupyter notebook 01_EDA_retail_sales.ipynb
```

### 4. Power BI Dashboard

1. Open Power BI Desktop
2. **Get Data → Text/CSV** → load all four files from `data/`
3. Set up the star schema relationships (see `powerbi/dashboard_guide.md`)
4. Copy the DAX measures from the guide
5. Build the 4 dashboard pages as specified

---

## Key Findings

| Insight | Finding |
|---------|---------|
| Top Revenue Category | Electronics (~22% of total revenue) |
| Best Margin Category | Sports (~42% avg margin) |
| Top Revenue Region | North (consistently exceeds target) |
| Worst Performing Region | Central (misses target 7/12 months) |
| Highest AOV Channel | Mobile App |
| Discount Risk | 21%+ band reduces margin by ~6–8 pp vs no-discount |
| Customer Concentration | Premium segment (20% of customers) → 45% of revenue |
| One-time Buyer Rate | ~35% — significant churn and re-engagement opportunity |

---

## Dashboard Preview

### Executive Overview
![Overview Dashboard](screenshots/powerbi_overview.png)

### Product Performance
![Product Performance](screenshots/powerbi_product_page.png)

### Regional KPIs
![Regional KPIs](screenshots/powerbi_regional_page.png)

### Python EDA — Monthly Revenue Trend
![Monthly Revenue Trend](screenshots/monthly_revenue_trend.png)

### Python EDA — Category Performance
![Category Performance](screenshots/category_performance.png)

---

## Business Recommendations

1. **Discount governance** — Cap Electronics discounts at 15%; implement an approval workflow for any discount above 15% to protect margins (~+2 pp improvement estimated).
2. **Mobile-first investment** — Mobile App users have the highest AOV; personalised push notifications and UX improvements can accelerate this channel.
3. **Central region intervention** — Dedicated sales support and localised promotions needed; budget reallocation from Central to West (higher margin per marketing spend) recommended.
4. **Customer retention programme** — Win-back campaign for 35% one-time buyers; loyalty tier for top-20% by lifetime value.
5. **Q4 inventory planning** — Start supplier negotiations by September; December revenue is ~18% above monthly average — stockout risk is real.

---

## SQL Highlights

**Window function — Channel revenue share by region:**
```sql
SELECT
    region, channel,
    ROUND(SUM(revenue), 2) AS revenue,
    ROUND(
        SUM(revenue) / SUM(SUM(revenue)) OVER (PARTITION BY region) * 100,
    2) AS channel_share_pct
FROM sales_transactions
GROUP BY region, channel;
```

**QoQ Growth using LAG:**
```sql
SELECT
    YEAR(date) AS year, QUARTER(date) AS quarter,
    ROUND(SUM(revenue), 2) AS quarterly_revenue,
    ROUND(
        (SUM(revenue) - LAG(SUM(revenue)) OVER (ORDER BY YEAR(date), QUARTER(date)))
        / NULLIF(LAG(SUM(revenue)) OVER (ORDER BY YEAR(date), QUARTER(date)), 0) * 100,
    2) AS qoq_growth_pct
FROM sales_transactions
GROUP BY YEAR(date), QUARTER(date);
```

---

## Author

**Atharva Korwar**  
Aspiring Data Analyst | Python · SQL · Power BI  
[LinkedIn](https://linkedin.com/in/atharvakorwar51237) · [GitHub](https://github.com/Atharva-512)

---

*Feel free to fork, star, or raise issues. Feedback welcome!*
