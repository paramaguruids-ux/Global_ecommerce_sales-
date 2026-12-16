# Global_ecommerce_sales-
My Excel Projects1 - Global_ecommerce_sales Dashboard

Overview & Business Objective: State the commercial goal of the analysis and link to 1. Global_ecommerce_sales.xlsx.

Dataset & Methodology: Document key columns (order date, country/region, category, revenue, quantity/orders), data-cleaning steps (missing values, duplicates, currency/date parsing), and KPI definitions.

Key Findings & Recommendations: Present your top quantitative takeaways alongside concrete actions for merchandising, regional operations, and marketing.

Visuals & Reproducibility: Embed exported charts (regional sales bar/map, monthly trend line, category breakdown) and list the exact script or notebook steps to reproduce the metrics.


  <img width="570" height="467" alt="Project 1" src="https://github.com/user-attachments/assets/ba3d8162-3075-4a37-96a8-32a96ac77982" />

## 🛠️ Key Skills & Technical Competencies

* **Data Modeling & Structuring:** Converted raw transactional records (2,000 rows) into a structured Excel Table (`Table1`) to enable dynamic referencing, scalable formulas, and clean separation between raw data (`Sales Data`), aggregations (`Pivot Table`), and presentation layers (`Dash Boards`).
* **Feature Engineering & Excel Formulas:**
  * Extracted temporal dimensions (`=YEAR()`, `=MONTH()`) from order timestamps for time-series and seasonality tracking.
  * Engineered order-level profitability KPIs (`Profit Margin = Profit / Total_Sales`) alongside summary-level metrics using `SUM()`, `AVERAGE()`, and structured table references.
* **Multi-Dimensional Pivot Analysis:** Built 6 dynamic Pivot Tables across two analytical tabs (`Pivot Table` and `Excutive Summary`) to slice revenue, unit volume, profit, and profit margins by `Region`, `Product_Category`, `Customer_Segment`, and `Year`.
* **Interactive Data Visualization & Dashboard Design:** Designed an executive-facing dashboard (`Dash Boards`) featuring 5 linked Pivot Charts and interactive Slicers for self-service filtering across business segments and regions.
* **Business & Financial Analysis:** Performed margin leakage diagnostics, discount-tier impact analysis, unit economics evaluation (shipping cost vs. average order value), and translated findings into actionable pricing and bundling recommendations.
