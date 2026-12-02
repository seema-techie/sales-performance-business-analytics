# Sales Performance & Business Analytics Dashboard

## Project Overview
An interactive business intelligence and analytics dashboard developed in **Microsoft Power BI** to evaluate retail sales performance, regional profitability, seasonal demand trends, and product-level revenue drivers.

![Sales Performance Dashboard](dashboard.png)

## Tools & Technologies
- **Microsoft Power BI** (Data Modeling, DAX, Interactive Visuals)
- **Power Query** (ETL, Data Cleaning & Type Standardization)
- **Microsoft Excel** (Source Data Inspection)

## Dataset
Sample Superstore retail dataset (`Orders`, `Returns`, and `People` tables) containing 5,009 orders across customer segments, product categories, regions, sales, discounts, quantities, and profit records.

## Data Preparation & Modeling
- Imported multi-sheet Excel data into Power BI and promoted lookup headers (`People` and `Returns`).
- Standardized column data types (`Date` for Order/Ship dates, `Decimal Number` for Sales/Profit/Discount, `Whole Number` for Quantity, and `Text` for IDs) in Power Query.
- Audited `Order ID`, `Category`, and `Region` fields for nulls while preserving multi-item order granularity.
- Created custom **DAX measures** for `Total Sales` (**$2.33M**), `Total Profit` (**$292.30K**), `Total Orders` (**5,009**), `Total Quantity`, `Profit Margin` (**12.56%**), and `Average Order Value`.

## Dashboard Features
- **Executive KPI Banner:** Real-time cards for Total Sales, Total Orders, Total Profit, and Profit Margin.
- **Interactive Slicers:** Dynamic cross-filtering by **Region** (`Central`, `East`, `South`, `West`), **Customer Segment** (`Consumer`, `Corporate`, `Home Office`), and **Category** (`Furniture`, `Office Supplies`, `Technology`).
- **Analytical Visuals:**
  - *Sales by Category* (Clustered Column Chart)
  - *Profit by Region* (Clustered Bar Chart)
  - *Monthly Sales Trend* (Jan–Dec Seasonality Line Chart)
  - *Top 10 Products by Sales* (Top-N Horizontal Bar Chart)

## Key Business Insights
1. **Category Revenue Leadership:** **Technology** generates the highest revenue (approx. $836K), followed closely by **Furniture** (approx. $754K) and **Office Supplies** (approx. $732K).
2. **Regional Profitability:** The **West** region leads in net profit (approx. $110K), followed by **East** (approx. $94K), while **Central** lags (approx. $40K) despite strong order volume.
3. **High-Revenue, Low-Margin Leakage:** **Furniture** drives the second-highest top-line sales (approx. $754K) but delivers the weakest profit margin due to heavy discounting on bulky sub-categories like Tables and Bookcases.
4. **Seasonal Demand Cycles:** Sales dip in **February** (approx. $60K), spike in **March** (approx. $208K), and surge sharply during Q4 in **September** (approx. $310K), **November** (approx. $355K), and **December** (approx. $330K).
5. **Top Product Driver:** The *Canon imageCLASS 2200 Advanced Copier* is the #1 revenue-generating product across the catalog (approx. $61.6K).

## Repository Files
- `Sales_Performance_Analytics.pbix` — Interactive Power BI Desktop report file
- `dashboard.png` — High-resolution dashboard preview
- `README.md` — Project documentation and analytical findings
