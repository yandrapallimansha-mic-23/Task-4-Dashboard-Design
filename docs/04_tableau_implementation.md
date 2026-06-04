# Tableau Implementation Guide

## 1. Connect Data
1. Open Tableau
2. Connect to your Kaggle Sales_Financial dataset
3. Validate data types (date, numeric, dimensions)

## 2. Create Calculated Fields
Create these calculations:

```tableau
[Total Sales] = SUM([Sales])
[Total Profit] = SUM([Profit])
[Profit Margin %] = SUM([Profit]) / SUM([Sales])
```

```tableau
[Sales Growth %] =
(SUM([Sales]) - LOOKUP(SUM([Sales]), -12)) / ABS(LOOKUP(SUM([Sales]), -12))
```

```tableau
[Profit Growth %] =
(SUM([Profit]) - LOOKUP(SUM([Profit]), -12)) / ABS(LOOKUP(SUM([Profit]), -12))
```

Note: For growth calculations, set table calculation to compute using Month of Order Date.

## 3. Build Dashboard Sheets
- KPI sheets (big number text):
  - Total Sales
  - Total Profit
  - Sales Growth %
  - Profit Growth %
- Monthly trend line: Sales and Profit over time
- Sales by Region bar chart
- Profit by Category chart
- Top 10 Products by Sales chart

## 4. Add Filters and Actions
- Global filters: Date, Region, Category, Segment
- Dashboard actions:
  - Filter actions between charts
  - Highlight actions for quick focus

## 5. Navigation Menu (If Possible)
- Build 3 dashboard tabs:
  - Overview
  - Region Analysis
  - Product Analysis
- Add navigation buttons to move across dashboards

## 6. Styling and Theme
- Apply the palette in assets/color_theme.md
- Use a consistent title style and spacing
- Use tooltips to keep visuals clean

## 7. Export Deliverable
- Save packaged workbook as deliverables/Task4_Dashboard.twbx
- Export dashboard images for PPT
