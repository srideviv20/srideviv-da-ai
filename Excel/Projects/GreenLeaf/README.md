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

![GreenLeaf Dashboard](https://github.com/srideviv20/sridevi-v-da-ai/raw/main/Excel/Projects/GreenLeaf/Excel/Projects/GreenLeaf/GreenLeaf_Dashboard.png)

## Business Questions & Key Findings

### Q1. Which Product Stopped Selling During 2025?

- Product Name: SpiceRoute Rice
- SKU: GL-004
- Category: Rice
- Brand: SpiceRoute
- Last Month of Sales: May 2025

**Finding:** SpiceRoute Rice (SKU: GL-004) recorded sales from January to May 2025. No sales were recorded from June to December 2025.

**Insight:** SpiceRoute Rice was identified as the product that stopped recording sales after May 2025.

### Q2. Which Salesperson Experienced the Highest Increase in Returns?

- Salesperson: SP07

- Highest return quarter: Q3 2024

- Returns in that quarter: 20

- Total returns: 44

Insight: SP07 recorded a significant increase in returns during Q3 2024.

### Q3. Which Product Category Had the Fastest Growth?

- Category: Atta

- 2024 Sales: ₹15,47,539.70

- 2025 Sales: ₹30,36,079.90

- Growth: 96.2%

Insight: Atta was the fastest-growing product category.

### Q4. How Much Does the Business Depend on Its Top 10 Retailers?

- Top 10 Retailer Sales: ₹4,35,966.80

- Total Sales: ₹2,62,74,924.40

- Top 10 Retailer Dependency: 1.66%

Insight: The top 10 retailers contributed approximately 1.66% of total sales.

### Q5. Identify Seasonal Sales Peaks

- Highest Sales Month: October 2025

- October Sales: ₹13,80,204.30

- Lowest Sales Month: July 2025

- July Sales: ₹8,84,867.00

Insight: October recorded the highest monthly sales in 2025.

### Q6. Identify Under-Served Towns and Retailer Types

- Retailer Type Distribution:

- Kirana Store: 102

- Medical Store: 21

- Supermarket: 40

- Hotel/Canteen: 25

- Wholesaler: 26

Insight: Kirana Stores had the highest retailer coverage, while Medical Stores had the lowest coverage.

Recommendation: Explore business opportunities in towns and retailer segments with lower coverage.

### Q7. Analyze On-Time and Late Delivery Performance

Metric

Result

Total Delivered Orders

4,133

On-time Deliveries

3,238

Late Deliveries

895

Average Delivery Days

2.67 days

Late Delivery Percentage

21.65%

Town-wise Late Delivery Finding:

- Highest late deliveries: Nellore

- Late deliveries in Nellore: 328

Recommendation: Investigate delivery delays in Nellore and improve delivery planning and monitoring.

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

## Conclusion

This project helped analyze GreenLeaf's sales and operational performance using Excel. Data cleaning, formulas, Pivot Tables, and dashboard visualizations were used to identify business insights and support data-driven decision-making.
