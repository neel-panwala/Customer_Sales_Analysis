# Online Retail Sales Analysis

An analysis of 13 months of online retail transactions (1 December 2010 to 9 December 2011) using Python, Pandas and Power BI. It looks at where revenue comes from, which products sell, and how customers buy.

## Key Findings

| Area | Finding |
|---|---|
| Total net revenue | About £9.73 million |
| Markets | The United Kingdom brings in 83.97% of net revenue, out of 38 countries |
| Best month | November 2011, about £1.46 million |
| Products | Among the 10 best sellers by quantity, 85123A earned the most (£104,462.75) despite ranking fifth in units |
| Customers | The top 10 customers contribute 16.53% of identified customer revenue |

*December 2011 is a partial month (up to 9 December), so do not compare it with full months. Product rankings exclude one unusually large order (invoice 581483, 80,995 units).*

## Recommendations

- **Reduce reliance on the UK.** Test targeted campaigns in the next largest markets: the Netherlands, EIRE, Germany and France.
- **Plan early for the year-end peak.** Revenue was much higher from September to November, so stock and staffing should be ready before then. One year of data cannot confirm that this repeats.
- **Look after high-value customers.** Offer loyalty benefits or early access to the biggest and most frequent buyers.
- **Judge products by revenue as well as units.** A high-selling item can earn relatively little.
- **Review manual adjustments.** 31 large negative entries total about £106,760 and should be checked separately from product returns.

## Power BI Dashboard

File: [`Reports/Customer_sales_analysis_Dashboard.pbix`](Reports/Customer_sales_analysis_Dashboard.pbix) (open with Power BI Desktop)

- **Retail Sales Overview:** headline figures, revenue over time and revenue by country
- **Product & Customer Analysis:** product and customer comparisons

## Dataset

[Online Retail dataset, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail): 541,909 rows and 8 columns (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`).

The data files are not included in this repository.

## Method

**Cleaning** (`notebooks/01_data_inspection.ipynb`)

- Removed 5,268 duplicate rows, leaving 536,641
- Investigated missing values (about 25% of rows have no `CustomerID`), negative quantities and zero or negative prices
- Added `Revenue` (`Quantity × UnitPrice`)
- Labelled each row by transaction type (product, shipping, discount, manual adjustment and others) and as a sale or return (based on the sign of `Quantity`)

**Exploratory analysis** (`notebooks/02_EDA.ipynb`)

- Revenue by country and by month
- Top products by quantity and their revenue
- Customer revenue, order frequency and average order value

## Project Structure

```text
Customer_Sales_Analysis/
├── Reports/
│   └── Customer_sales_analysis_Dashboard.pbix
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   └── 02_EDA.ipynb
├── .gitignore
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the libraries: `pip install pandas numpy matplotlib openpyxl jupyter`
3. Download the dataset from the link above.
4. In both notebooks, change the `D:\...` file paths to match your computer. The first notebook reads the Excel file and saves `online_retail_cleaned.csv`, which the second one loads.
5. Run `01_data_inspection.ipynb`, then `02_EDA.ipynb`.

## Limitations

- Net revenue includes shipping and accounting adjustments, not only product sales.
- Customer analysis leaves out rows without a `CustomerID`.
- "Return" covers every negative quantity, including some stock write-offs.


## Author

Neel