# B2C Ecommerce Sales Dashboard

## Project Overview

This project focuses on analysing B2C E-Commerce sales data using Microsoft Power BI.

An interactive dashboard was developed to analyse business performance, sales, profitability, product categories, payment preferences, geographical performance, and monthly profit trends.

The dashboard includes interactive quarterly and state-level filters, allowing users to explore business performance across different periods and geographical locations.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Cleaning and Transformation
- Data Visualization

## Dataset Description

The project uses two CSV datasets:

**1. Details.csv**

Contains sales transaction details, including:

- Order ID
- Amount
- Profit
- Quantity
- Category
- Sub-Category
- PaymentMode
- AVG

**2. Orders.csv**

Contains order and customer information, including:

- Order ID
- Order Date
- CustomerName
- State
- City

The datasets contain 1,579 sales detail records and 520 unique orders,covering January to December 2021.

## Data Modelling

The two datasets were connected using the common `Order ID` column.

- Orders table: One side
- Details table: Many side
- Relationship: One-to-Many

This relationship allows sales transaction details to be analysed using order dates, customer information, states, and cities.

## Dashboard Features

The dashboard includes the following visualizations and KPIs:

1. Total Records
2. Sum of Amount
3. Sum of Profit
4. Average Profit
5. Sum of AVG
6. Average Profit by Category
7. Sum of Profit by Category
8. Profit Analysis by Category and Sub-Category
9. Quantity Distribution by Payment Mode
10. Top 5 States with Highest Profit
11. Monthly Profit Analysis
12. Quarterly Filters (Qtr 1, Qtr 2, Qtr 3, Qtr 4)
13. State-Level Filtering

## Key Objectives

- Analyse overall sales and profitability.
- Compare profit performance across product categories.
- Identify the most profitable product sub-categories.
- Understand customer payment preferences.
- Identify states contributing the highest profit.
- Analyse monthly and quarterly business performance.
- Explore geographical performance using interactive filters.
- Present business insights through interactive visualizations.

## Project Files

The repository is organized as follows:

```
Background Image/
│   └── Dark Gradient.png
│
├── Datasets/
│   ├── Details.csv
│   └── Orders.csv
│
├── Screenshots/
│   ├── screenshot1.PNG
│   ├── screenshot2.PNG
│   ├── screenshot3.PNG
│   ├── screenshot4.PNG
│   ├── screenshot5.PNG
│   ├── screenshot6.PNG
│   ├── screenshot7.PNG
│   └── screenshot8.PNG
│
├── B2C Ecommerce Sales Dashboard.pbix
│
└── README.md
```

## Dashboard Preview

The following screenshots demonstrate the dashboard under different filter selections.

### 1. Overall Dashboard

![Overall Dashboard](Screenshots/screenshot1.PNG)

### 2. State-Level Analysis

![Punjab State Analysis](Screenshots/screenshot7.PNG)

![Maharashtra State Analysis](Screenshots/screenshot8.PNG)

### 3. Quarterly Analysis

**Quarter 1**

![Quarter 1 Dashboard](Screenshots/screenshot2.PNG)

**Quarter 2**

![Quarter 2 Dashboard](Screenshots/screenshot3.PNG)

**Quarter 3**

![Quarter 3 Dashboard](Screenshots/screenshot4.PNG)

**Quarter 4**

![Quarter 4 Dashboard](Screenshots/screenshot5.PNG)

### 4. State Filter

![State Filter Selection](Screenshots/screenshot6.PNG)

## Learning Outcomes

Through this project, I gained practical experience in:

- Connecting and working with multiple datasets.
- Creating relationships between tables.
- Cleaning and transforming data using Power Query.
- Creating measures using DAX.
- Designing interactive Power BI dashboards.
- Applying filters and slicers for dynamic analysis.
- Analysing sales and profitability trends.
- Presenting business insights through data visualization.

## Conclusion

This project helped me strengthen my practical understanding of Microsoft Power BI, data modelling, DAX, and business data analysis.
It demonstrates how raw e-commerce data can be transformed into meaningful business insights through interactive dashboards and visualizations.

This project is part of my continuous learning journey in Data Analytics and Business Intelligence.
