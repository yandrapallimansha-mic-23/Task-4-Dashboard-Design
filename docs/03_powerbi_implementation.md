# Power BI Implementation Guide

## 1. Load Data
1. Open Power BI Desktop
2. Get Data -> Text/CSV or Excel
3. Load your Kaggle Sales_Financial dataset
4. In Power Query:
   - Set data types
   - Remove null/duplicate rows
   - Create Year, Month, Year-Month columns

## 2. Create DAX Measures
Create these measures:

```DAX
Total Sales = SUM('SalesData'[Sales])
Total Profit = SUM('SalesData'[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

```DAX
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('SalesData'[Order Date]))
Profit PY = CALCULATE([Total Profit], SAMEPERIODLASTYEAR('SalesData'[Order Date]))
Sales Growth % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
Profit Growth % = DIVIDE([Total Profit] - [Profit PY], [Profit PY], 0)
```

## 3. Build Visuals
- Card visuals:
  - Total Sales
  - Total Profit
  - Sales Growth %
  - Profit Growth %
- Line chart:
  - Axis: Year-Month
  - Values: Total Sales, Total Profit
- Bar chart:
  - Sales by Region
- Bar/column chart:
  - Profit by Category
- Table or bar chart:
  - Top 10 Products by Sales

## 4. Add Interactivity
- Add slicers for Date, Region, Category, Segment
- Enable visual interactions (cross-filter)
- Add tooltip page for detailed point-level metrics

## 5. Add Navigation (If Possible)
- Create pages: Overview, Region Analysis, Product Analysis
- Add buttons and use bookmarks/page navigation

## 6. Styling
- Apply colors from assets/color_theme.md
- Keep consistent number format and visual titles
- Align visuals to a grid for clean layout

## 7. Export Deliverable
- Save as deliverables/Task4_Dashboard.pbix
- Export selected visuals for PPT if needed
