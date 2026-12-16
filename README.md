# Online Retail Sales Analysis

## Project Overview

This project explores an online retail transaction dataset to understand sales performance, product demand, customer behaviour, and revenue trends.

Using Python and Pandas, I performed data cleaning, transaction investigation, and Exploratory Data Analysis (EDA) to identify meaningful business insights.

The goal is to transform raw transaction data into useful information that can support better business decisions.

## Objectives

- Clean and prepare raw retail transaction data.
- Investigate sales, returns, and financial adjustments.
- Analyse revenue across different countries.
- Identify monthly revenue trends.
- Understand top-performing products.
- Analyse customer revenue and purchasing behaviour.
- Identify important business insights.

## Tools & Technologies

- **Python** – Data analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Analysis environment
- **Power BI** – Planned interactive dashboard

## Dataset

The project uses the Online Retail dataset.

**Original dataset:**
- Rows: 541,909
- Columns: 8

**Main columns:**
- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Project Structure

```text
Customer_sales_analysis/
│
├── Data/
│   ├── raw/
│   └── processed/
│       └── online_retail_cleaned.csv
│
├── Notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   └── 02_EDA.ipynb
│
└── README.md
```

## Data Cleaning

The following cleaning and preparation steps were performed:

- Inspected dataset structure and data types.
- Identified missing values.
- Removed 5,268 duplicate records.
- Investigated negative quantities and transaction values.
- Created a Revenue column using Quantity × UnitPrice.
- Cleaned product descriptions.
- Categorised transaction types.
- Created transaction status categories.
- Saved the cleaned dataset for further analysis.

**Final cleaned dataset:** 536,641 rows.

## Exploratory Data Analysis

The analysis covered four major areas:

### 1. Country Analysis

- Analysed revenue across 38 countries.
- Identified the United Kingdom as the largest market.
- Compared revenue across the top-performing countries.

**Key insight:** The United Kingdom contributed approximately 83.97% of total net revenue.

### 2. Monthly Revenue Analysis

- Analysed revenue month by month.
- Created a monthly revenue trend visualization.
- Identified the highest and lowest observed revenue months.

**Key insight:** November 2011 recorded the highest monthly revenue, approximately £1.46 million.

*Note: December 2011 contains data only up to December 9, so it represents a partial month.*

### 3. Product Analysis

- Identified the top-selling products by quantity.
- Compared product quantity with revenue.
- Investigated an unusually large bulk transaction.
- Performed a separate ranking excluding that transaction for sensitivity analysis.

**Key insights:**
- Product 23166 led the adjusted quantity ranking with 78,033 units.
- Product 85123A led the adjusted top-10 revenue ranking with £104,462.75.
- Higher sales quantity does not always mean higher revenue.

### 4. Customer Analysis

- Identified 4,372 customers with available CustomerID values.
- Calculated total revenue per customer.
- Analysed customer order frequency.
- Calculated average net revenue per invoice.
- Investigated customers with negative net revenue.
- Compared the contribution of the top 10 customers.

**Key insights:**
- Customer 14646 generated the highest net revenue: £279,489.02.
- Customer 14911 had the highest invoice frequency: 248 invoices.
- The top 10 customers contributed approximately 16.53% of identified customer revenue.

## Overall Business Insights

1. Revenue is highly concentrated in the United Kingdom.
2. November 2011 was the strongest observed month.
3. Product quantity and revenue rankings can differ significantly.
4. A small group of customers contributes a meaningful share of revenue.
5. Returns and accounting adjustments should be investigated separately from normal product sales.
6. Large unusual transactions should be investigated before deciding whether to exclude them.

## Important Notes

- Total net revenue includes all transaction types, including operational and accounting adjustments.
- Customer analysis excludes transactions with missing CustomerID values.
- The adjusted top-product ranking excludes one unusually large bulk transaction only for sensitivity analysis; the original cleaned dataset retains it.
- Negative revenue does not always represent a normal product return.
- December 2011 is a partial month in this dataset.

## Project Status

- [x] Data understanding and cleaning
- [x] Transaction and revenue investigation
- [x] Country analysis
- [x] Monthly revenue analysis
- [x] Product analysis
- [x] Customer analysis
- [x] Initial visualizations
- [ ] Interactive Power BI dashboard
- [ ] Final project documentation and presentation

## What I Learned

Through this project, I practised:

- Data cleaning with Pandas.
- Handling missing values and duplicates.
- Creating new analytical features.
- Grouping and aggregating transaction data.
- Investigating unusual transactions.
- Performing Exploratory Data Analysis.
- Creating charts using Matplotlib.
- Converting analytical results into business insights.

---

**Author:** Neel

**Project:** Online Retail Sales Analysis