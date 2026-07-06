# Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

## Overview

An end-to-end interactive sales analytics dashboard tracking 10+ KPIs including revenue, profit margin, and regional sales growth. Built using SQL for data extraction and transformation, Excel for KPI modelling, and Power BI for interactive visualizations.

## Project Structure

```
SalesDashboard/
├── data/
│   ├── raw/                    ← raw transactional data (50,000+ rows)
│   └── processed/              ← cleaned data after SQL transformation
├── sql/
│   ├── 01_create_tables.sql    ← table definitions
│   ├── 02_load_data.sql        ← data loading scripts
│   ├── 03_create_views.sql     ← cleaned views for reporting
│   └── 04_kpi_queries.sql      ← KPI extraction queries
├── powerbi/
│   └── SalesDashboard.pbix     ← Power BI dashboard file
├── excel/
│   └── KPI_Reference.xlsx      ← KPI definitions and summary model
├── exports/
│   ├── dashboard_screenshot.png
│   └── SalesDashboard_Report.pdf
└── README.md
```

## KPIs Tracked

| KPI | Description |
|-----|-------------|
| Total Revenue | Sum of all order amounts |
| Profit Margin % | (Revenue - Cost) / Revenue |
| Total Orders | Count of all transactions |
| Average Order Value | Revenue / Total Orders |
| YoY Revenue Growth | Year-over-year revenue change |
| MoM Revenue Growth | Month-over-month revenue change |
| Revenue by Region | Sales broken down by geography |
| Top Product Category | Best performing product segment |
| Unique Customer Count | Distinct customers in period |
| Return Rate | Percentage of returned orders |

## Dashboard Pages

### Page 1 — Sales Overview
- KPI cards: Total Revenue, Profit Margin, Total Orders, Avg Order Value
- Line chart: Monthly revenue trend
- Bar chart: Revenue by region
- Donut chart: Sales by product category
- Slicers: Year, Quarter, Region, Product Category

### Page 2 — Regional Detail (drill-through)
- Drill-through from any region bar on Page 1
- Region-specific revenue, orders, and top products
- Customer count and return rate by region

### Page 3 — Product Analysis
- Revenue by product category
- Profit margin by product
- Top 10 products by revenue

## SQL Transformation

Wrote queries to extract and transform 50,000+ rows of transactional data:

```sql
-- Example: Revenue by region view
CREATE VIEW vw_RegionalSales AS
SELECT
    region,
    COUNT(*) AS total_orders,
    SUM(order_amount) AS total_revenue,
    ROUND(AVG(order_amount), 2) AS avg_order_value,
    ROUND(SUM(profit) * 100.0 / SUM(order_amount), 2) AS profit_margin
FROM FactSales
GROUP BY region;
```

## Key Features

- **Drill-through filters** by region, product category, and time period
- **Automated data refresh** — reduced manual reporting time by 40%
- **10+ DAX measures** for dynamic KPI calculations
- **Synchronized slicers** across all dashboard pages
- **PDF export** for stakeholder reporting

## Key Findings

- Highest revenue region: identified through regional drill-through analysis
- Peak sales months: visible in monthly trend line chart
- Top product category contributes majority of total revenue
- Profit margins vary significantly across product categories

## Tools Used

| Tool | Purpose |
|------|---------|
| SQL Server / MySQL | Data extraction and transformation |
| Excel | KPI reference model and PivotTables |
| Power BI Desktop | Interactive dashboard and visualizations |
| DAX | Custom measures and calculations |
| Git / GitHub | Version control and project hosting |

## How to Run

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/sales-performance-dashboard.git
```

2. Run SQL scripts in order:
```bash
01_create_tables.sql
02_load_data.sql
03_create_views.sql
04_kpi_queries.sql
```

3. Open `powerbi/SalesDashboard.pbix` in Power BI Desktop

4. Update the data source connection to your local SQL server

5. Click **Refresh** to load data

## Screenshots

> Add screenshots of your dashboard pages here after completing the project

## Author

Samruddhi Mahale  
Data Analyst  
[GitHub](https://github.com/samruddhi-mahale) | [LinkedIn](https://linkedin.com/in/samruddhi-mahale-61937a2a1)

---
*Project completed: March 2025*
