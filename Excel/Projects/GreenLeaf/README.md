# GreenLeaf Staples & Foods – Sales Analytics

## Project Details
- **Project Name:** GreenLeaf Staples & Foods
- **Project ID:** T05
- **Territory:** Andhra Pradesh
- **Project Type:** Excel Data Analytics
- **Analysis Period:** 2024–2025
- **Currency:** INR (₹)
- **Tool:** Microsoft Excel 365

## Project Objective
To analyze sales, retailer performance, salesperson achievement, product performance, and returns using Excel.

## Data Cleaning
- Reviewed Orders, Retailers, SKUs, Salespersons, Returns, and Retailer Feedback tables.
- Removed 64 exact duplicate order rows from the cleaned copy.
- Standardized SKU formats and date formats.
- Corrected 12 Price Per Case mismatches using the SKU master.
- Replaced 45 missing scheme discounts with 0%.
- Replaced missing salesperson IDs with Unassigned.
- Filled missing return reasons with Not recorded.
- Documented data quality issues in the Issue Log.

## Business Rules
- Order Value = Cases × Price Per Case × (1 − Scheme Discount %).
- Only Delivered orders count as sales.
- Cancelled orders are retained for cancellation analysis.
- Delivered orders with missing Cases are excluded from sales KPIs.
- Missing feedback ratings remain blank and are excluded from average rating calculations.

## Dashboard Features
- Total Sales and Order KPIs
- Monthly Sales Trend
- Category-wise Sales Performance
- Salesperson Target vs Actual Sales
- Top 10 Retailers
- Quarterly Returns Analysis
- Returns by Reason
- Product-wise Yearly Sales Comparison
- Category-wise Yearly Sales Comparison
- Interactive slicers for Year, Category, Town, Salesperson, and other available fields.

## Key Management Insights

### Category Growth
- Atta was the fastest-growing category.
- 2024 Sales: ₹15,47,539.70
- 2025 Sales: ₹30,36,079.90
- Growth: Approximately 96.2%.

### Returns Analysis
- SP07 recorded the highest returns with 44.
- Q3-2024 recorded a spike of 20 returns for SP07.
- Damaged in transit was the most common return reason, with 48 records.

### Product Performance
- All 16 SKUs recorded sales in both 2024 and 2025.
- No discontinued or stopped-selling product could be identified from the available data.

## Limitations
- One missing SKU requires further verification.
- 17 Delivered orders with missing Cases were excluded from sales KPIs.
- Four returns recorded in January 2026 were retained and excluded from the 2024–2025 analysis.
- Missing salesperson IDs were classified as Unassigned.

## Tools & Skills
- Microsoft Excel 365
- Data Cleaning and Validation
- Excel Formulas and XLOOKUP
- SUMIFS
- PivotTables and PivotCharts
- Interactive Dashboard
- Business Data Analysis
