# Auto Parts Sales & Inventory Analytics Dashboard (Power BI + PostgreSQL)

An end-to-end Business Intelligence dashboard analyzing revenue, profit margins, product performance, supplier reliability, and warehouse stock distribution across **600K+ orders** and **25K auto parts**.

## Tech Stack
- **Database:** PostgreSQL (SQL Views: `vw_pbi_sales`, `vw_pbi_parts`, `vw_pbi_inventory_suppliers`)
- **BI & Visualization:** Microsoft Power BI Desktop (Data Modeling, Star-Schema Relationships, DAX Measures, Drill-Through Navigation)
- **UI/UX Styling:** Custom JSON Corporate Theme (`#0B2545` Navy & Corporate Blue palette)

## Dashboard Pages & Key Insights

### 1. Executive Overview
- **KPIs Tracked:** Total Revenue (**21.05bn**), Total Profit (**7.02bn**), Profit Margin (**33.37%**), Total Orders (**600K**), and Return Rate (**1.79%**).
- **Visuals:** Monthly revenue trend, revenue split by sales channel, Top 5 revenue-generating auto parts, and regional revenue vs. profit margin analysis.

![Executive Overview](01_executive_overview.png)

### 2. Product Performance
- Evaluates category-level profitability, brand/manufacturer revenue vs. profit margin distribution, and high-return-rate products to flag quality bottlenecks.
- Supports **Drill-Through** from product categories directly into detailed inventory and stock breakdowns.

![Product Performance](02_product_performance.png)

### 3. Quality & Inventory
- Monitors warehouse-wise stock distribution, return reason breakdowns, supplier lead time & reliability scores, and part-level inventory stock tables.

![Quality & Inventory](03_quality_inventory.png)

## Repository Files
- `Auto_Parts_Sales_Analytics_Dashboard.pdf` – 3-page interactive-layout PDF report export
- `auto_parts_theme.json` – Custom Power BI JSON theme configuration
- `01_executive_overview.png` / `02_product_performance.png` / `03_quality_inventory.png` – High-resolution dashboard page previews
