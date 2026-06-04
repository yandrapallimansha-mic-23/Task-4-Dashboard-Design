# Dashboard Blueprint

## Layout (Single Page)
- Top row: 4 KPI cards (Sales, Profit, Sales Growth %, Profit Growth %)
- Left panel: slicers/filters
- Center: monthly Sales and Profit trend (time-series)
- Bottom left: Sales by Region
- Bottom center: Profit by Category
- Bottom right: Top 10 Products by Sales

## Interactivity Requirements
- Slicers:
  - Date range
  - Region
  - Category
  - Segment (if available)
- Clicking chart elements must cross-filter other visuals

## Time-Series Analysis Requirements
- Monthly trend line for Sales
- Monthly trend line for Profit
- Optional rolling 3-month average

## Navigation Menu (If Possible)
- Add 3 buttons/tabs:
  - Overview
  - Region Analysis
  - Product Analysis
- Use bookmarks (Power BI) or navigation buttons (Tableau)

## Stakeholder-Friendly Design Rules
- Keep dashboard to one main story: growth + profitability
- Avoid overcrowding with too many visuals
- Add clear titles with business language
- Use tooltips for extra detail instead of extra charts
