# 📈 African Stock Market Analysis: Data Cleaning, Exploratory Analysis & Interactive Dashboard

## Project Overview

This project demonstrates an end to end data analytics workflow using historical financial market data from five African countries: **Nigeria, South Africa, Ghana, Uganda, and Zimbabwe**.

The primary objective was to transform multiple independent CSV files into a single, analysis-ready dataset through automated data cleaning and feature engineering with Python. The cleaned dataset was then explored using exploratory data analysis (EDA) before being prepared for visualization in Power BI.

Rather than simply cleaning the data, this project documents the analytical thought process behind every decision, from identifying inconsistencies across datasets to engineering new features that improve business understanding.

---

## Business Problem

Financial market data is rarely stored in a standardized format. Different markets publish different variables, naming conventions, and levels of detail, making comparative analysis difficult.

This project addresses that challenge by:

* Standardizing historical market data from multiple African markets.
* Creating a unified dataset suitable for cross-country analysis.
* Identifying structural differences between stocks, market indices, and currency exchange rates.
* Preparing the data for business intelligence reporting.

---

## Dataset

The analysis combines historical market data from the following countries:

* Nigeria
* South Africa
*  Ghana
*  Uganda
* 🇿🇼Zimbabwe

The combined dataset contains three categories of financial instruments:

* Company Stocks
* Stock Market Indices
* Currency Exchange Rates


# Data Cleaning Process

A reusable Python function was developed to automatically clean every CSV file.

The cleaning process included:

* Removing duplicate records
* Removing completely empty rows
* Eliminating unnecessary "Unnamed" columns
* Standardizing column names
* Removing whitespace from text fields
* Converting price columns into numeric format
* Cleaning percentage values
* Converting dates into datetime format
* Combining multiple CSV files into one master dataset

Instead of cleaning each dataset manually, the workflow automatically loops through every CSV file, making the process scalable and reproducible.

---

# Data Validation

After merging the datasets, several validation checks were performed:

* DataFrame information review (`info()`)
* Duplicate detection
* Missing value assessment
* Column consistency checks
* Data type verification

During validation, I discovered that the **Volume** column contained a significant number of missing values.

Rather than immediately replacing these values, I investigated the cause.

---

# Analytical Thought Process

Instead of assuming the missing values represented poor data quality, I returned to the original datasets to understand why the values were absent.

This investigation revealed that:

* Some datasets represented **company stocks**
* Some represented **stock market indices**
* Others represented **currency exchange rates**

Since currency exchange datasets do not typically report trading volume, the missing values were expected rather than erroneous.

This prevented inappropriate imputation and preserved the integrity of the dataset.

---

# Feature Engineering

To improve the analytical value of the dataset, several new variables were created.

### Country

Each record was automatically assigned its corresponding country based on the source file.

### Stock

A Stock column was generated from the filename to identify the financial instrument.

### Asset Type

A custom Python function classified every record into one of three categories:

* Stock
* Index
* Currency

This enables meaningful comparisons across different asset classes.

### Volume Available

A Boolean feature indicating whether trading volume exists for a given observation.

### Volume Display

A reporting-friendly version of the trading volume column where missing values are displayed as zero while preserving the original data.

---

# Exploratory Data Analysis

Several visualizations were created to explore market behaviour, including:

* Average stock price over time
* Country-level price trends
* Number of observations by country
* Average daily percentage change
* Top performing securities by average price
* Trading volume trends
* Asset type distribution

These analyses provide an initial understanding of historical market behaviour before dashboard development.

---

# Key Findings

* Nigeria contributed the largest proportion of observations within the combined dataset.
* Currency exchange datasets naturally lacked trading volume information.
* Investigating the missing values led to the discovery of different financial instrument types.
* Creating an **Asset Type** classification significantly improved the analytical flexibility of the dataset.
* The automated cleaning pipeline allows additional datasets to be incorporated with minimal modification.

---

# Technologies Used

### Programming

* Python
* Pandas
* NumPy
* Matplotlib

```


# Skills Demonstrated

* Data Cleaning
* Data Validation
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Financial Data Analysis
* Business Intelligence
* Data Visualization
* Python Programming
* Power BI
* Git Version Control
* Analytical Problem Solving

---

# Future Improvements

Future iterations of this project could include:

* Live market data integration using financial APIs
* Time series forecasting
* Risk analysis using volatility metrics
* Portfolio optimization
* Streamlit web application
* Automated data refresh pipeline

---

# Author

**Success Teminijesu**

Aspiring Data Analyst with a strong interest in financial analytics, business intelligence, and data storytelling. I enjoy building end-to-end analytics solutions that transform raw data into actionable insights using Python, SQL, Excel, and Power BI.

**Connect with me on
Whatsapp : +2348133414747
email: temini532@gmail.com

---

## Final Note

One aspect of this project that I'm particularly proud of is that it wasn't just about writing code. While validating the data, I noticed a large number of missing values in the **Volume** column. Instead of treating them as errors, I investigated the source data and discovered that the missing values belonged to **currency exchange datasets**, where trading volume is not reported. This led me to engineer an **Asset Type** classification (Stock, Index, and Currency), resulting in a cleaner dataset and more meaningful analysis. That experience reinforced an important lesson: effective data analysis starts with understanding the data, not just cleaning it.
