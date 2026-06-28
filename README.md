# ananthansd_bitsom_ba_2511331_part1_data_cleaning
Part 1: Business Data Cleaning, Validation & Excel Reporting

Problem Summary

This project focuses on cleaning, validating, and analyzing retail order-level sales data exported from multiple business systems. The dataset contained data quality issues such as inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, and order status inconsistencies.
The objective was to create a clean and analysis-ready dataset, document all data quality issues, and generate business reports using Excel.

Dataset Description

Dataset File:
- raw_orders.xlsx
Cleaned Dataset:
- cleaned_orders.xlsx

The dataset contains order-level information including customer details, product details, sales information, discounts, shipping information, payment status, and order status.

Tools Used:

- Microsoft Excel
- Pivot Tables
- Excel Formulas
- Data Validation Techniques
- Conditional Formatting

Cleaning Steps Performed:

Text Cleaning

- Removed leading and trailing spaces.
- Standardized capitalization across text fields.
- Corrected inconsistent category and status values.

Date Cleaning

- Standardized order_date and ship_date formats.
- Validated date values.
- Identified records where ship_date occurred before order_date.

Missing Value Handling

- Missing Region values filled with "Unknown".
- Missing Ship Mode values filled with "Unknown".
- Missing Discount values treated as 0 where applicable.

Duplicate Handling

- Identified and removed exact duplicate rows.
- Identified duplicate order IDs with conflicting information and flagged them for review.

Calculated Fields Created:

- cleaned_discount
- calculated_sales
- calculated_profit
- profit_margin
- shipping_delay_days
- order_month
- order_year
- data_quality_flag

Business Rules Applied:

- Missing region values were replaced with "Unknown".
- Missing ship mode values were replaced with "Unknown".
- Missing discounts were treated as 0.
- Negative discounts were flagged as invalid.
- Discounts above 50% were flagged as invalid.
- Ship dates earlier than order dates were flagged as invalid.
- Cancelled orders were excluded from completed sales reporting.
- Failed payments were excluded from completed sales reporting.
- Refunded orders were analyzed separately.

Data Quality Findings:

Missing Values

- Missing Region: 25
- Missing Ship Mode: 21
- Missing Discount: 18

Duplicate Analysis

- Exact Duplicate Rows Found: 20
- Exact Duplicate Rows Removed: 20
- Duplicate Order IDs Found: 24
- Records Flagged for Review: 24

Discount Issues

- Negative Discounts: 15
- Discounts Above 50%: 8

Date Issues

- Ship Date Before Order Date: 91

Order Status Issues

- Cancelled Orders: 145
- Returned Orders: 163
- Failed Payments: 69
- Refunded Payments: 71

Pivot Reports Created

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub-Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded/Cancelled/Failed Orders by Region
6. Monthly Sales Trend

Key Business Insights:

- A significant number of cancelled and returned orders were identified.
- Multiple duplicate order IDs require further business review.
- Several records contained invalid discount values.
- Shipping process quality issues were identified through records where ship dates occurred before order dates.
- Regional and category-level sales analysis provided visibility into business performance trends.

Assumptions:

- Maximum valid discount assumed to be 50%.
- Missing discounts were treated as 0 when sufficient sales information was available.
- Duplicate order IDs with conflicting information were retained for business review.

Limitations:

- Source system errors cannot be fully corrected without business input.
- Conflicting duplicate order records require manual investigation.
- Analysis is based solely on the provided dataset.
