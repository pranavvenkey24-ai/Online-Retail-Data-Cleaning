# DS-3: Data Cleaning – Online Retail Dataset

## 1. Project Overview

This project focuses on cleaning and preprocessing a real-world retail transaction dataset using Python. The objective is to identify and handle missing values, duplicate records and outliers, perform categorical encoding, and compare the dataset before and after cleaning.

## 2. Dataset Information

- **Dataset:** Online Retail
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Original Records:** 541,909
- **Original Columns:** 8
- **Domain:** Online Retail Transactions
- **Period:** December 2010 – December 2011

### Dataset Columns

| Column | Description |
|---|---|
| InvoiceNo | Transaction invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 4. Data Cleaning Process

### 4.1 Initial Data Exploration
- Examined dataset dimensions and column names.
- Checked data types and statistical summaries.
- Identified missing values and duplicate records.
- Inspected sample records.

### 4.2 Duplicate Handling
- Identified 5,268 duplicate records.
- Removed exact duplicate rows.
- Verified that no duplicate records remained.

### 4.3 Missing Value Handling

**Description**
- Identified 1,454 missing values.
- Recovered 1,342 descriptions using StockCode mapping.
- Replaced the remaining 112 missing descriptions with "Unknown".

**CustomerID**
- Identified 135,080 missing values in the original dataset.
- Retained missing values because CustomerID is an identifier and cannot be reliably inferred.

### 4.4 Outlier Detection
- Used the Interquartile Range (IQR) method.
- Detected outliers in Quantity and UnitPrice.
- Visualised outliers using boxplots.
- Retained extreme values because they may represent legitimate bulk purchases, returns or special transaction adjustments.

### 4.5 Categorical Encoding
- Identified categorical columns.
- Applied One-Hot Encoding to the Country column.
- Converted 38 country categories into binary columns.

## 5. Before and After Comparison

| Metric | Original Dataset | Cleaned Dataset |
|---|---:|---:|
| Rows | 541,909 | 536,641 |
| Columns | 8 | 8 |
| Duplicate Records | 5,268 | 0 |
| Missing Description | 1,454 | 0 |
| Missing CustomerID | 135,080 | 135,037 |

The cleaned dataset retains all original columns. The encoded dataset contains 45 columns after One-Hot Encoding.

## 6. Files Included

| File | Description |
|---|---|
| DS3_Data_Cleaning_Online_Retail.ipynb | Google Colab notebook containing the cleaning process |
| Online_Retail_Cleaned.zip | Compressed cleaned dataset |
| Online_Retail_Encoded.zip | Compressed encoded dataset |

## 7. Conclusion

The Online Retail dataset was successfully cleaned and preprocessed. Duplicate records were removed, missing product descriptions were handled, outliers were investigated, and categorical encoding was performed.

The final datasets are ready for further data analysis.
