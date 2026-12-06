# Power BI Build Guide

1. Open Power BI Desktop.
2. Select Home → Get Data → Text/CSV and import `sales_data.csv`.
3. In Power Query, set `Order Date` to Date; `Quantity` and `Year` to Whole Number; `Sales`, `Profit`, `Discount`, and `Profit Margin` to Decimal Number.
4. Rename the query/table to `Orders`, then Close & Apply.
5. Add the measures in `DAX_Measures.txt`.
6. Add Card visuals for Total Sales, Total Profit, Total Orders, Profit Margin %, and Total Quantity.
7. Add a Line chart: Axis = Order Date (month hierarchy); Values = Total Sales.
8. Add a Clustered bar chart: Axis = Region; Values = Total Sales.
9. Add a Donut chart: Legend = Category; Values = Total Sales.
10. Add a bar chart: Axis = Product Name; Values = Total Sales; sort descending and apply Top N = 10.
11. Add slicers for Year, Region, Category, and Segment.
12. Save as `Sales_Performance_Analysis.pbix`.

For accurate monthly ordering, create a proper Date table and sort month names by month number if you use month labels without year.
