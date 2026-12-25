# Sales Performance Dashboard (Excel)

![Dashboard Preview](Code_Generated_Image.png)

An interactive Excel Sales Performance Dashboard built on **1,200 orders (2024–2025)** for Brightdesk Supply (fictional dataset). Designed for business owners and managers to track revenue, profit, and trends without manual calculations.

## Key Features
- **Interactive Filters:** Dynamic dropdowns for Year, Region, Category, and Channel powered by `SUMIFS` and `COUNTIFS`.
- **KPI Cards & YoY Comparison:** Automated tracking of Total Revenue ($617,457.09), Total Profit ($235,356.69), Orders (1,200), and Average Order Value ($514.55) with 2025 vs. 2024 growth comparisons.
- **Native PivotTables:** 4 PivotTables analyzing performance by product, region, month, and channel.
- **Automated QA & Data Validation:** A dedicated `Validation` sheet with **22 automated checks** verifying unique Order IDs, missing values, formula accuracy, and pivot consistency (all **PASS**).
- **Client-Friendly Instructions:** Includes a clear `Instructions` sheet so non-technical users can easily update and use the workbook.

## Workbook Structure
1. `Dashboard` — Filters, KPI cards, insight line, and charts
2. `Instructions` — User guide and sheet overview
3. `Sales Data` — 1,200 order records in an Excel Table (`SalesData`)
4. `Pivot Tables` — Summary tables by product, region, month, and channel
5. `Calculations` — Formula engine behind the dashboard
6. `Validation` — 22 automated data quality & arithmetic checks
7. `Lists` — Dropdown references and product price list

## How to Use
Download `Sales_Dashboard_Portfolio.xlsx`, open it in Microsoft Excel, and use the blue dropdown filters on the `Dashboard` sheet to explore the data.
