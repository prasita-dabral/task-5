# Financial Performance Analysis — Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on exploring and analysing financial performance data using Python. The objective is to understand sales, profitability, discounts and business performance across different products, countries and customer segments.

The analysis includes data inspection, data cleaning, validation, feature engineering and exploratory data analysis (EDA). The cleaned dataset will later be used to develop an interactive Power BI dashboard.

## Objectives

- Understand the structure and quality of the financial dataset.
- Identify and handle missing values and duplicate records.
- Validate numerical values and financial relationships.
- Analyse sales, profit and discount patterns.
- Compare financial performance across products, countries and customer segments.
- Examine monthly sales and profitability trends.
- Prepare a clean dataset for Power BI visualisation.

## Dataset Description

**Dataset:** Microsoft Financial Sample

**File:** `Financial Sample.xlsx`

The dataset contains financial performance records with the following key attributes:

| Column              | Description                 |
| ------------------- | --------------------------- |
| Segment             | Customer segment            |
| Country             | Country of operation        |
| Product             | Product category            |
| Discount Band       | Discount classification     |
| Units Sold          | Number of units sold        |
| Manufacturing Price | Manufacturing cost per unit |
| Sale Price          | Selling price per unit      |
| Gross Sales         | Sales before discounts      |
| Discounts           | Discount amount             |
| Sales               | Net sales                   |
| COGS                | Cost of Goods Sold          |
| Profit              | Profit generated            |
| Date                | Transaction reporting date  |
| Month Number        | Month number                |
| Month Name          | Month name                  |
| Year                | Reporting year              |

### Dataset Summary

- **Rows:** 700
- **Columns:** 16
- **Time period:** September 2013 – December 2014
- **Countries:** 5
- **Products:** 6
- **Customer segments:** 5

## Tools and Technologies

- **Python 3.11**
- **Jupyter Notebook**
- **Pandas** — data manipulation and cleaning
- **NumPy** — numerical operations
- **Matplotlib** — data visualisation
- **Seaborn** — statistical visualisation
- **Pathlib** — file path handling

## Project Workflow

### 1. Data Loading and Inspection

- Imported the Excel dataset using Pandas.
- Checked dataset dimensions, column names and data types.
- Reviewed sample records and descriptive statistics.

### 2. Data Cleaning

- Standardised column names by removing leading and trailing spaces.
- Identified missing values.
- Checked for exact duplicate records.
- Standardised categorical text values.
- Converted date and numerical columns to appropriate data types.
- Handled missing Discount Band values where the corresponding discount was zero.

### 3. Data Validation

Performed validation checks to assess data consistency and reliability:

- Checked missing and duplicate records.
- Validated date fields against year and month information.
- Checked negative and zero numerical values.
- Investigated unusual values and potential outliers.
- Validated financial relationships:
  - Sales = Gross Sales − Discounts
  - Profit = Sales − COGS

### 4. Feature Engineering

Created additional analytical features:

- Year
- Month Number
- Month-Year
- Year-Month
- Quarter
- Profit Margin (%)
- Row Discount (%)

### 5. Exploratory Data Analysis

Performed analysis across the following areas:

**Overall Financial Performance**

- Total Sales
- Total Profit
- Total COGS
- Total Discounts
- Overall profitability

**Distribution Analysis**

- Distribution of sales and profit.
- Distribution of units sold.
- Analysis of numerical variables.

**Product Performance**

- Sales by product.
- Profit by product.
- Comparison of product profitability.

**Geographical Performance**

- Country-wise sales.
- Country-wise profit.
- Comparison of financial performance across countries.

**Customer Segment Analysis**

- Sales by customer segment.
- Profit by customer segment.
- Segment-wise performance comparison.

**Time-Series Analysis**

- Monthly sales trends.
- Monthly profit trends.
- Changes in financial performance over time.

**Discount Analysis**

- Discount distribution.
- Sales and profit across discount bands.
- Relationship between discounts and profitability.

**Correlation Analysis**

- Examined relationships between numerical financial variables.

## Key Data Quality Findings

The initial dataset inspection identified:

- 53 missing values, all in the Discount Band column.
- No exact duplicate rows.
- Missing Discount Band records were associated with zero discounts.
- 58 records had negative profit, which were retained as valid business observations rather than automatically removed.
- Financial relationships between sales, gross sales, discounts, COGS and profit were checked.

## Business Questions

The analysis aims to answer:

1. Which products generate the highest sales and profit?
2. Which countries contribute most to overall revenue?
3. Which customer segments are the most profitable?
4. How do sales and profit change over time?
5. How do discounts relate to sales and profitability?
6. Are there products or segments generating negative profit?
7. Which areas may offer opportunities to improve profitability?

## Project Structure

```text
Financial-Performance-Analysis/
│
├── data/
│   └── Financial Sample.xlsx
│
├── Financial_Performance_EDA.ipynb
│
├── financial_eda_outputs/
│   └── financial_sample_cleaned.csv
│
└── README.md
```

## Author

**Prasita Dabral**

GitHub: [prasita-dabral](https://github.com/prasita-dabral)
