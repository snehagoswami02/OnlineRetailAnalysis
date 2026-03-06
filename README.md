# OnlineRetailAnalysis
End-to-End Data Analysis using Python, SQL, and Power BI
Project Overview

This project demonstrates a complete data analytics workflow where raw transactional retail data is processed, analyzed, and transformed into meaningful business insights.

Using Python for data preprocessing, SQL for analytical queries, and Power BI for visualization, the project builds a pipeline that converts raw sales records into an interactive business intelligence dashboard.

The main goal of the analysis is to understand:

Customer purchasing behavior

Sales trends over time

Product performance

Customer engagement levels

Product return patterns

The final output is an interactive Power BI dashboard that enables users to explore key business metrics and insights.

Tools & Technologies
Technology	Role in Project
Python	Data extraction and preprocessing
Pandas	Data manipulation and cleaning
SQLite	Local database storage
SQL	Analytical querying
Power BI	Data visualization and dashboard creation
DAX	Calculation of business metrics

These tools together replicate a typical modern data analytics workflow used in organizations.

Dataset Information

The dataset used for this analysis comes from the Online Retail dataset available from the UCI Machine Learning Repository.

Dataset characteristics:

One Excel file containing two sheets

Transaction records from 2009–2011

Customer purchase data across multiple countries

Contains over 1 million retail transactions

Key fields in the dataset include:

Invoice Number

Product Description

Quantity Purchased

Unit Price

Customer ID

Invoice Date

Country

The dataset represents real-world retail transactions, making it ideal for performing business-oriented data analysis.

Because the dataset file is large, it is not stored directly in the repository.

Data Analytics Pipeline

The project follows a structured analytics workflow:

Raw Dataset (Excel)
        ↓
Data Cleaning & Transformation (Python)
        ↓
Structured Storage (SQLite Database)
        ↓
SQL Query Analysis
        ↓
Processed Data Export (CSV Files)
        ↓
Interactive Dashboard (Power BI)

This pipeline demonstrates how multiple tools can work together to support end-to-end data analysis.

Data Cleaning & ETL Process (Python)

The raw dataset required several preprocessing steps before performing analysis.

Major cleaning tasks performed include:

Loading both dataset sheets

Merging the sheets into a single dataset

Removing missing records

Eliminating duplicate entries

Converting invoice dates to datetime format

Creating additional time-based columns (Year, Month, Week, Quarter)

Standardizing column names

Saving the cleaned dataset into a SQLite database

These transformations ensure the dataset is structured and reliable for further analysis.

SQL Data Analysis

After cleaning the dataset, SQL queries were used to perform analytical operations and generate datasets used in Power BI.

Several important analyses were conducted.

Sales Transaction Summary

A dataset was created containing valid sales transactions.

Key metrics calculated:

Total quantity sold

Total revenue generated

Customer purchase records

Monthly and weekly sales activity

This dataset forms the foundation of the dashboard’s revenue analysis.

Product Demand Analysis

SQL queries were used to identify products with the highest purchase volume.

This analysis helps businesses determine:

Which products are most popular

Which items contribute most to revenue

Potential inventory priorities

Customer Activity Analysis

Customer behavior was analyzed using metrics such as:

Total spending by customer

Number of active purchasing months

Most recent purchase date

Customers were later classified into segments based on their activity levels.

Product Returns Analysis

Retail businesses must carefully track returns because they directly affect profitability.

The returns analysis highlights:

Total value of returned items

Countries with higher return levels

Products with frequent returns

This allows businesses to identify potential quality or logistics issues.

Power BI Dashboard

The final stage of the project is the creation of an interactive Power BI dashboard.

The dashboard combines all processed datasets and presents insights through visualizations that allow users to explore the data dynamically.

To improve user experience, two visual themes were created:

Light Theme – suitable for presentations and printed reports

Dark Theme – optimized for modern dashboards and screen viewing

Both themes display the same data insights while offering different visual experiences.
