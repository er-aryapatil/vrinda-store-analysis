# Vrinda Store Annual Sales Analysis (Excel Dashboard)

An interactive Excel dashboard analysing sales for Vrinda Store, an online fashion retailer selling ethnic and western wear across e-commerce platforms in India.

## Problem Statement
Understand who buys, where they buy, and how sales perform, to help the store plan its next year. Key questions:
- How do orders and sales compare month by month?
- Do men or women contribute more to sales?
- Which channels, categories and states drive revenue?
- What is the order status breakdown (delivered, returned, cancelled, refunded)?

## Dataset
- **31,047 orders** with 21 columns: Order ID, Cust ID, Gender, Age, Age Group, Date, Month, Status, Channel, SKU, Category, Size, Qty, Amount (INR), ship-city, ship-state, B2B and more.
- Sheet `Vrinda Store` holds the raw data. Other sheets hold the pivot tables and charts.

## Tools & Techniques
- Microsoft Excel
- Data cleaning (e.g. adding Age Group and Month columns)
- Pivot Tables and Pivot Charts
- Slicers (Month, Channel, Category)
- Dashboard design

## Dashboard Charts
1. Orders vs Sales (monthly)
2. Sales: Men vs Women
3. Order Status
4. Top 5 States by Sales
5. Orders: Age vs Gender
6. Orders by Channel

## Key Insights
- Women generate *64%* of sales vs 36% for men.
- Women order more than men in every age group. Adults are the largest segment (34.6% of orders from women, 15.5% from men), followed by Teenagers (21.1% women, 9.2% men) and Seniors (13.7% women, 5.9% men).
- *Amazon* is the top channel (35% of orders), followed by Myntra (23%) and Flipkart (22%).
- Top 5 states by sales: *Maharashtra (2.99M)*, Karnataka (2.65M), Uttar Pradesh (2.10M), Telangana (1.71M) and Tamil Nadu (1.68M).
- *92%* of orders are delivered. Returns (3%), cancellations (3%) and refunds (2%) make up the rest.
- Monthly sales stay steady between roughly 1.6M and 1.9M, with a small peak in March.

## Recommendations
- Target women aged in the highest-order age groups with focused campaigns.
- Strengthen inventory and ads in Maharashtra, Karnataka and Uttar Pradesh.
- Prioritise Amazon, Myntra and Flipkart for promotions.
- Investigate reasons for returns and cancellations to cut losses.

## Dashboard Preview
![Dashboard](images/dashboard.png)

## Files
- `Vrinda_Store_excel_report.xlsx`: full workbook with data, pivots and dashboard

## How to Use
Download the `.xlsx` and open it in Excel (desktop). Use the slicers to filter by Month, Channel and Category.

## Author
Manasvi, BE Computer Engineering, Mumbai University
