# Superstore Sales Dashboard (Excel)

An Excel dashboard that analyzes four years of retail sales data (2014 to 2017) to show sales trends, product profitability and regional performance on a single page.

![Dashboard preview](images/dashboard.png)

## Overview

I built this project to practice turning raw sales records into a clear, decision-ready summary using only Microsoft Excel. It uses pivot tables, pivot charts and formulas, and ends with a one-page dashboard and three written business insights.

## Dataset

- Source: Superstore sales dataset (Kaggle)
- 9,994 order lines, 21 columns, January 2014 to December 2017
- Key fields: Order Date, Category, Sub-Category, Region, Sales, Quantity, Discount, Profit

## What the dashboard shows

**KPIs**

| Metric | Value |
|---|---|
| Total Sales | about 2.30M |
| Total Profit | about 286K |
| Profit Margin | about 12.5% |
| Number of Orders | 5,009 |
| Average Order Value | about 459 |

**Charts**

1. Monthly Sales by Year (line chart)
2. Sales and Profit by Category (column chart)
3. Sales and Profit by Sub-Category (column chart)
4. Sales and Profit by Region (column chart)

## Key insights

- **Seasonality:** Sales peak in September and again in November and December every year, so campaigns and activations are best planned ahead of those months.
- **Profitability gap:** Furniture brings about 742K in sales but only about 18K in profit (a margin near 2.5%). Tables, Bookcases and Supplies are loss-making, and Machines sells about 189K with very little profit, so pricing and discounts in these areas deserve a review.
- **Regions:** West leads in both sales (about 725K) and profit (about 108K). South has the lowest sales (about 392K), which makes it the clearest growth opportunity.

## How it was built

1. Imported the CSV and converted it into an Excel Table.
2. Added `Year` and `Month` helper columns using `YEAR()` and `MONTH()`.
3. Built four pivot tables (trend, category, sub-category, region) and a pivot chart for each.
4. Calculated the KPIs on a Dashboard sheet with `SUM`, `COUNTA(UNIQUE())` and simple ratios.
5. Placed the charts and KPIs in a grid and added a short insights box.
6. Checked pivot totals against the source data to confirm they matched.

## Files

```
Superstore-Sales-Dashboard/
├── Superstore Sales Dashboard.xlsx   # full workbook (data, pivots, dashboard)
├── Superstore Sales Dashboard.pdf    # one-page dashboard export
├── images/
│   └── dashboard.png                 # preview image
└── README.md
```

## Skills practiced

Excel Tables, pivot tables and pivot charts, formulas (`SUM`, `COUNTA`, `UNIQUE`, `YEAR`, `MONTH`), data checking, dashboard layout and writing business insights.

## Possible improvements

- Add slicers for Year and Region so the dashboard can be filtered
- Add a profit-by-discount view to explain the loss-making products
- Rebuild the same dashboard in Power BI or Looker Studio

## Author

Shoummo Sadique  
EEE student, MIST
[LinkedIn](https://www.linkedin.com/in/shoummo)
