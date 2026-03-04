# 📊 Sales Performance Dashboard — Power BI

## Overview
An interactive Power BI dashboard analyzing retail sales across regions, 
categories, and time to identify profit drivers and underperforming segments.

## Dashboard Preview
![Dashboard](dashboard_screenshot.png)

## Business Questions Answered
- Which regions and sub-categories drive the most sales?
- How is sales trending year over year?
- Which categories have the highest profit margins?

## Tools Used
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Dataset: Sample Superstore (~10,000 orders, 2014–2017)

## Key DAX Measures
```dax
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

YoY Sales Growth % =
VAR CurrentYear = [Total Sales]
VAR PriorYear = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Sample - Superstore'[Order Date]))
RETURN DIVIDE(CurrentYear - PriorYear, PriorYear, 0)
```

## Key Insights
- Phones and Chairs are the top revenue-generating sub-categories
- Technology has the highest profit margin across all years
- Office Supplies profit margin improved consistently from 2014 to 2017

## Files
| File | Description |
|------|-------------|
| `superstore_sales_dashboard.pbix` | Power BI project file |
| `dashboard_screenshot.png` | Dashboard preview |
