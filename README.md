# Sales Performance Dashboard (Power BI)

**Author:** Vishavdeep Singh

Sales and profit analysis across products and Indian cities, 2024-2025.
The data is synthetic (generated for this project).

## Contents
- `data/`: star schema (1 fact table, 3 dimensions)
- `powerbi/measures.dax`: DAX measures
- `powerbi/theme.json`: report theme
- `screenshots/`: add report page images here

## Build in Power BI Desktop
1. Get data > Text/CSV: load all four files. Check that date columns have type Date.
2. Model view, create one-to-many, single-direction relationships:
   - dim_date[Date] to fact_sales[OrderDate]
   - dim_product[ProductID] to fact_sales[ProductID]
   - dim_region[RegionID] to fact_sales[RegionID]
3. Mark dim_date as a date table. Sort Month by MonthNo.
4. Add each measure from measures.dax using New measure (one at a time). Format the % measures as percentage.
5. View > Themes > Browse for themes: select theme.json.
6. Create the pages:
   - **Overview:** cards (Sales, Profit, Margin %, Orders), monthly sales line chart, Year slicer
   - **Products:** sales by category (bar), product table with profit and margin
   - **Regions:** sales by zone and city (bar), matrix of zone by year with YoY %
7. Save as `powerbi/Sales_Dashboard.pbix` and export screenshots.

## Check your numbers (no filters)
| Measure | Expected |
|---|---|
| Total Sales | 105,825,147.50 |
| Total Profit | 27,317,039.50 |
| Total Orders | 6,000 |
| Sales 2024 | 50,084,020.50 |
| Sales 2025 | 55,741,127.00 |
| YoY % (2025) | 11.30% |
