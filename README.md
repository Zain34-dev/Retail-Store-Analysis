# Retail Sales Data Analysis and Reporting System

Week 01, Task 01 of the System Bytes Data Science Internship.

## Overview
This project analyzes retail sales data from the Sample Superstore dataset to answer business questions about revenue, products, regions and seasonal trends. It covers the full workflow: loading, cleaning, analysis, visualization and reporting.

## Dataset
- **Source:** Sample Superstore (Kaggle)
- **Original file:** `Sample - Superstore.csv`
- **Cleaned file:** `superstore_cleaned.csv`
- **Limitation:** the dataset has no Payment Method column, so the payment method question could not be answered.

## Tools
Python, NumPy, Pandas, Matplotlib, Jupyter Notebook

## What was done
1. **Data loading and exploration:** shape, data types, summary statistics, missing values and duplicates.
2. **Data cleaning:** converted dates to datetime, trimmed text, checked for invalid quantities and prices, created a `Unit Price` column.
3. **Sales analysis:** total revenue, average order value, top product, top category, top region, total orders, best month and average quantity per order.
4. **Visualization:** category sales, monthly trend, top 10 products, order value distribution and regional sales.
5. **Business insights:** category share, products to promote, regional performance, seasonality, discount impact and loss-making sub-categories.
6. **NumPy:** used to verify revenue and average order value calculations.

## Key findings
- Total revenue: **$2,297,200.86** across **5,009 orders** (average order value **$458.61**)
- Technology is the top category (36.4% of sales); the West is the top region
- November, December and September make up about 43% of all sales
- Average profit turns negative once discounts reach 30%
- Tables, Bookcases and Supplies are the only loss-making sub-categories

The full write-up is in the business insights report (PDF).

## Repository structure
```
Week-01-Retail-Sales-Analysis/
├── data/
│   ├── Sample - Superstore.csv
│   └── superstore_cleaned.csv
├── notebook.ipynb
├── charts/
├── Retail_Sales_Insights_Report.pdf
└── README.md
```

## How to run
1. Clone the repository.
2. Install the libraries: `pip install numpy pandas matplotlib jupyter`
3. Open `notebook.ipynb` in Jupyter and run all cells in order.

## Author
Muhammad Zain Khalid
