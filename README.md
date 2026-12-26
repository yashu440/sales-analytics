# Sales Analytics Project
## Overview
This project demonstrates end-to-end data analytics using Microsoft Excel, SQL Server, and Power BI. The objective is to analyze sales transaction data, identify business patterns, and provide insights through interactive dashboards and SQL-based analysis.
**Problem Statement:** Organizations need to understand sales performance across multiple dimensions (products, regions, customers, payment methods) to make data-driven business decisions. This project creates a complete pipeline from raw data to actionable insights.
---
## Project Objectives

1. Load and structure sales transaction data into a SQL Server database
2. Clean and standardize data to ensure consistency and quality
3. Analyze sales performance using SQL queries
4. Create interactive dashboards for business stakeholders
5. Identify key performance trends and patterns
6. Support decision-making through data visualization

---

## Dataset Description

### Dataset Specifications

| Property | Details |
|----------|---------|
| **Total Records** | 1,000 sales transactions |
| **Data Fields** | 12 columns |
| **Date Range** | 2025-01-01 to 2026-08-04 |
| **Source Format** | CSV, Excel, and SQL INSERT statements |

### Data Columns

| Column | Data Type | Description |
|--------|-----------|-------------|
| Order_ID | String | Unique transaction identifier (e.g., ORD-0001) |
| Customer_Name | String | Customer name |
| Gender | String | Customer gender (Male/Female) |
| Age | Integer | Customer age |
| Product | String | Product purchased |
| Region | String | Sales region |
| Quantity | Integer | Units purchased |
| Unit_Price | Decimal | Price per unit |
| Discount | Decimal | Discount percentage (0-15%) |
| Sales | Decimal | Total sale amount |
| Order_Date | Date | Transaction date |
| Payment_Method | String | Payment type |

### Data Characteristics

**Products:** 10 categories including Laptop, Monitor, Smartphone, Tablet, Smartwatch, Router, Printer, Keyboard, Mouse, Headphones

**Regions:** 6 geographic regions (Mogadishu, Hargeisa, Bosaso, Kismayo, Garowe, Baidoa)

**Payment Methods:** 4 types (Card, Cash, Mobile Money, Bank Transfer)

**Age Distribution:** 18-65 years

---

## Tools and Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Data Cleaning | Microsoft Excel | Remove duplicates, standardize values, validate formats |
| Database | Microsoft SQL Server | Store and analyze structured data |
| Analysis | T-SQL | Query and aggregate sales data |
| Visualization | Power BI | Create interactive dashboards and reports |

---

## Implementation

### Phase 1: Data Preparation (Excel)

**Objective:** Ensure data quality before analysis

**Activities:**
- Import raw data into Excel
- Identify duplicate records
- Handle missing values
- Standardize text values (e.g., region names, payment methods)
- Validate date formats and numeric fields
- Remove records with critical data quality issues

**Challenges Addressed:**
- Inconsistent capitalization in region names (e.g., "hargeisa" vs "Hargeisa")
- Mixed date formats (YYYY-MM-DD vs DD/MM/YYYY)
- Inconsistent payment method naming (e.g., "CARD" vs "Card")
- Missing values in multiple columns

**Output:** Cleaned dataset prepared for database import

### Phase 2: Database Setup and Data Loading (SQL Server)

**Objective:** Create structured database and load cleaned data

**Database Schema:**

```sql
CREATE TABLE Sales_customer (
    Order_ID VARCHAR(20) PRIMARY KEY,
    customer_name VARCHAR(100),
    gender VARCHAR(10),
    age INT,
    product VARCHAR(50),
    region VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(10,2),
    discount DECIMAL(5,2),
    sales DECIMAL(10,2),
    Order_Date DATE,
    payment_method VARCHAR(50)
);
```

**Data Loading:** Imported 1,000 transaction records using INSERT statements provided in `sales project 3.sql`

### Phase 3: Data Analysis (SQL Server)

**Objective:** Extract business insights through exploratory data analysis

**Key SQL Queries:**

**1. Transaction Overview**
```sql
SELECT 
    COUNT(*) AS Total_Transactions,
    COUNT(DISTINCT customer_name) AS Unique_Customers,
    COUNT(DISTINCT product) AS Product_Categories,
    COUNT(DISTINCT region) AS Regions
FROM Sales_customer;
```
Purpose: Understand data scope and unique dimensions

**2. Product Performance Analysis**
```sql
SELECT 
    product,
    COUNT(*) AS Transaction_Count,
    SUM(quantity) AS Total_Quantity,
    SUM(sales) AS Total_Sales,
    AVG(sales) AS Avg_Sale_Amount
FROM Sales_customer
GROUP BY product
ORDER BY Total_Sales DESC;
```
Purpose: Identify which products generate most revenue and volume

**3. Regional Sales Analysis**
```sql
SELECT 
    region,
    COUNT(*) AS Order_Count,
    SUM(sales) AS Total_Sales,
    AVG(sales) AS Avg_Transaction_Value
FROM Sales_customer
GROUP BY region
ORDER BY Total_Sales DESC;
```
Purpose: Compare sales performance across regions

**4. Customer Segmentation**
```sql
SELECT 
    customer_name,
    COUNT(*) AS Purchase_Frequency,
    SUM(sales) AS Customer_Lifetime_Value,
    AVG(sales) AS Avg_Purchase_Value
FROM Sales_customer
GROUP BY customer_name
ORDER BY Customer_Lifetime_Value DESC;
```
Purpose: Identify high-value customers and repeat buyers

**5. Payment Method Preference**
```sql
SELECT 
    payment_method,
    COUNT(*) AS Transaction_Count,
    SUM(sales) AS Total_Sales,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM Sales_customer), 2) AS Percentage
FROM Sales_customer
GROUP BY payment_method
ORDER BY Total_Sales DESC;
```
Purpose: Understand payment preferences and patterns

**6. Discount Impact**
```sql
SELECT 
    discount,
    COUNT(*) AS Transaction_Count,
    SUM(sales) AS Total_Sales,
    AVG(sales) AS Avg_Sale
FROM Sales_customer
GROUP BY discount
ORDER BY discount ASC;
```
Purpose: Analyze relationship between discount levels and sales volume

**7. Gender-Based Analysis**
```sql
SELECT 
    gender,
    COUNT(*) AS Transaction_Count,
    SUM(sales) AS Total_Sales,
    SUM(quantity) AS Total_Units
FROM Sales_customer
GROUP BY gender;
```
Purpose: Compare purchasing patterns by gender

### Phase 4: Dashboard Development (Power BI)

**Objective:** Create interactive visualizations for stakeholders

**Dashboard Architecture:**

**Page 1: Sales Overview**
- KPI cards displaying total sales, order count, quantity sold, average order value
- Monthly sales trend (line chart)
- Sales by product (bar chart)
- Sales by region (geographic or comparative chart)
- Sales by payment method (pie/donut chart)
- Interactive product slicer for dynamic filtering

**Page 2: Detailed Analytics**
- Top-performing products ranked by revenue
- Product quantity analysis
- Top customers by sales contribution
- Sales distribution by discount level
- Average order value comparison across products

**Power BI Features Used:**
- DAX measures for calculations
- Power Query for data transformation
- KPI cards with conditional formatting
- Interactive slicers and filters
- Cross-filtering between visualizations

---

## Key Findings

### Sales Performance
- Database contains 1,000 transaction records
- Multiple product categories with varying performance
- Six geographic regions with different sales characteristics
- Payment method distribution shows customer preferences

### Product Insights
- Product category performance varies significantly
- Some products show higher transaction frequency than others
- Unit prices range widely across product categories

### Regional Patterns
- Geographic distribution of sales across six regions
- Regional revenue contribution varies
- Specific regions show distinct purchasing patterns

### Customer Behavior
- Repeat purchase patterns identified in customer data
- Customer lifetime value varies significantly
- Payment method preferences differ by customer segment

### Data Quality Observations
- Dataset contains some data quality issues (inconsistent formatting, missing values, invalid dates like "2025-99-99")
- After cleaning, data is suitable for analysis and visualization

---

## Challenges and Solutions

### Challenge 1: Inconsistent Data Formatting
**Issue:** Region names had inconsistent capitalization, payment methods used different cases
**Solution:** Standardized all text values to consistent format before database import
**Impact:** Improved data aggregation accuracy in reports

### Challenge 2: Date Format Inconsistency
**Issue:** Dates stored in multiple formats (YYYY-MM-DD and DD/MM/YYYY)
**Solution:** Converted all dates to standard YYYY-MM-DD format during data preparation
**Impact:** Enabled accurate date-based filtering in Power BI

### Challenge 3: Missing Values
**Issue:** Multiple columns contained missing or null values
**Solution:** Identified records with critical missing data and excluded from analysis where appropriate
**Impact:** Reduced bias in aggregated metrics

### Challenge 4: Data Validation Errors
**Issue:** Some records contained invalid data (e.g., age = 0, Order_Date = "2025-99-99")
**Solution:** Flagged and documented these records; included with caveats in analysis
**Impact:** Maintained data integrity while preserving dataset size

---

## Limitations

**Data Scope:**
- Analysis limited to 1,000 transactions; insights may not generalize to larger datasets
- Historical data covers only 20 months (2025-2026)
- Geographic scope limited to 6 specific regions

**Analysis Limitations:**
- Causation relationships not established (e.g., correlation between discount and sales volume)
- External factors (seasonality, market conditions) not considered
- No predictive modeling performed
- Customer demographic data limited to age and gender

**Technical Limitations:**
- Dashboard updates are manual (not automated)
- No real-time data refresh capability
- Mobile device optimization not implemented

**Data Quality:**
- Dataset contains records with invalid or missing data
- No validation rules enforced at data entry point
- Some date values fall outside realistic ranges

---

## Future Improvements

**Short-term Enhancements:**
- Implement automated data refresh schedule
- Add data validation rules to prevent invalid entries
- Develop drill-down capabilities in Power BI dashboard
- Create customer segmentation analysis

**Medium-term Enhancements:**
- Connect Power BI directly to SQL Server for live data
- Implement role-based access control for dashboards
- Add predictive analytics for demand forecasting
- Develop profitability analysis across product categories

**Long-term Improvements:**
- Integrate additional data sources (inventory, marketing, operational costs)
- Implement real-time data pipeline
- Develop machine learning models for customer behavior prediction
- Create benchmarking reports against industry standards

---

## Learning Outcomes

This project provided practical experience in:

**Data Management:**
- Identifying and handling data quality issues
- Standardizing inconsistent data formats
- Structuring data for relational database storage

**SQL Development:**
- Writing aggregate queries using GROUP BY and aggregate functions
- Using CAST for data type conversion
- Ordering and filtering results for business insights

**Business Intelligence:**
- Designing dashboards for different stakeholder needs
- Creating meaningful KPIs and metrics
- Using visualization to communicate data insights
- Implementing interactive filtering for user exploration

**Problem Solving:**
- Troubleshooting data inconsistencies
- Designing solutions that balance data quality with dataset completeness
- Adapting analysis methods based on data characteristics

---

## Project Files

```
sales-analytics-project/
├── README.md                           # This file
├── sales project 3.sql                 # SQL INSERT statements
├── Sales_Analytics_Dashboard.pbix      # Power BI dashboard file
├── sales_data.csv.xlsx                 # Source data
└── screenshots/
    ├── page1-sales-overview.png        # Dashboard page 1
    └── page2-product-customer.png      # Dashboard page 2
```

---

## How to Use This Project

**To Review the Analysis:**
1. Examine `sales project 3.sql` to understand data structure
2. Review SQL queries in Phase 3 for analysis methodology
3. Open Power BI file to interact with dashboards

**To Reproduce the Analysis:**
1. Create SQL Server database with schema provided
2. Execute INSERT statements to load data
3. Run analysis queries against the database
4. Import cleaned data into Power BI
5. Recreate visualizations following dashboard structure

**To Extend the Project:**
- Add new data sources and append to existing table
- Implement additional SQL queries for deeper analysis
- Create new dashboard pages for specific business questions
- Develop automated data refresh process

---

## Conclusion

This project demonstrates a complete data analytics workflow: from data preparation through exploratory analysis to visualization and reporting. It shows how different tools work together to transform raw data into actionable business insights. The process revealed important patterns in product performance, regional sales, and customer behavior while highlighting the importance of data quality in analysis.
