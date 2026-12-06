# Sales Performance Analysis using Excel and Power BI

## Portfolio project
This repository contains a complete sales analytics portfolio project with a generated sample dataset, Excel analysis workbook, interactive HTML dashboard, Power BI DAX measures, and project report.

**Important data note:** The transaction data is synthetic and generated for demonstration/learning. Do not describe it as real company data or claim real business impact.

## Files
- `sales_data.csv` — 1,200 sample transaction rows
- `Sales_Performance_Analysis.xlsx` — raw data and analysis worksheets
- `index.html` — interactive dashboard (open in a browser; internet is required for Chart.js CDN)
- `DAX_Measures.txt` — measures to recreate KPI calculations in Power BI
- `Sales_Performance_Report.pdf` — project report and findings
- `Power_BI_Build_Guide.md` — instructions to recreate the dashboard in Power BI Desktop
- `monthly_sales_trend.png`, `sales_by_region.png`, `sales_by_category.png` — chart images

## How to use
1. Open `Sales_Performance_Analysis.xlsx` and inspect the `Sales Data` sheet.
2. Open Power BI Desktop → Get Data → Text/CSV or Excel Workbook.
3. Load `sales_data.csv` (table name `Orders`) or the Excel `Sales Data` sheet.
4. In Power Query, confirm date and numeric data types, then Close & Apply.
5. Add measures from `DAX_Measures.txt`.
6. Build cards for Total Sales, Total Profit, Total Orders, Profit Margin and Total Quantity.
7. Add a monthly sales line chart, sales by region bar chart, category doughnut chart, and top products bar chart.
8. Add slicers for Year, Region, and Category.

## Suggested resume line
Built a sales performance analytics portfolio project using Excel and Power BI, preparing and analysing 1,200 synthetic transaction records; developed KPI measures and interactive visualizations for revenue, profit, regional performance, product categories and monthly trends.

## Limitations
A native `.pbix` file must be created and saved in Power BI Desktop. This package provides the dataset, measures, and build guide, but does not claim to contain a native Power BI file.
