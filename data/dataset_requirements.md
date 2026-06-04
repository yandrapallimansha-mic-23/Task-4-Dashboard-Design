# Dataset Requirements (Kaggle Sales_Financial)

Choose any Kaggle dataset that matches these fields.

## Mandatory Columns
- Order Date (date)
- Sales (numeric)
- Profit (numeric)
- Region (text)
- Category or Product (text)

## Optional but Recommended
- Quantity
- Discount
- Segment/Customer Type
- Country/State/City

## Data Preparation Rules
- Ensure date column is parsed as date type
- Remove duplicate rows
- Handle null Sales/Profit values
- Standardize category naming (no trailing spaces)
- Keep a monthly granularity for trend analysis

## Derived Fields to Create
- Year
- Month
- Year-Month
- Profit Margin = Profit / Sales
- YoY Sales Growth %
- YoY Profit Growth %

## Sample KPI Formula Logic
- Total Sales = SUM(Sales)
- Total Profit = SUM(Profit)
- Profit Margin % = SUM(Profit) / SUM(Sales)
- Sales Growth % = (Current Period Sales - Previous Period Sales) / Previous Period Sales
