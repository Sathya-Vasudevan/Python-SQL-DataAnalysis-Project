# Python-SQL-DataAnalysis-Project
Complete Data Analytics Portfolio Project with end-to-end industry standard Data Analysis of Customer Shopping Trends from Retail Data using Python and SQL.

# Project Overview

This project analyzes 3,900 customer shopping transactions to uncover insights into:

* Spending patterns

* Consumer demographics

* Product demand

* Subscription behavior

* Discount influence on purchases

* Customer loyalty segmentation

The dataset combines e-commerce behavioral attributes, purchase history, pricing, product details, and customer demographics.
Python was used for data preprocessing & feature engineering, while SQL was used for analytical querying and insights extraction.

# Features Included

Demographics: Age, Gender, Location, Subscription Status

Product Attributes: Item Purchased, Category, Size, Color, Season

Purchase Details: Purchase Amount, Discount Applied, Promo Code Used

Behavioral Insights: Previous Purchases, Shipping Type, Frequency of Purchases

Feedback: Review Rating

# Data Preprocessing Workflow

Data cleaning and preparation was performed using Python. Key steps:

✔ Loaded dataset using pandas

✔ Inspected structure using .info() and .describe()

✔ Identified missing values (only in Review Rating)

✔ Filled missing ratings using median value per product category

✔ Standardized column names to snake_case

✔ Applied feature engineering:

| Engineered Feature        | Description                                       |
| ------------------------- | ------------------------------------------------- |
| `age_group`               | Age binned into defined demographic ranges        |
| `purchase_frequency_days` | Derived from customer behavior patterns           |
| Removed `promo_code_used` | Dropped due to redundancy with `discount_applied` |


✔ Verified consistency before exporting

✔ Loaded processed dataset into a PostgreSQL database for querying

# SQL Analysis

A set of structured SQL queries were used to extract key business insights.
Some examples include:
# 1. Revenue by Gender
<img width="444" height="87" alt="Revenue by Gender" src="https://github.com/user-attachments/assets/572e415d-b25c-417e-8a51-1664b02f28ee" />


# 2. Customer Segmentation
<img width="511" height="251" alt="Customer Segmentation" src="https://github.com/user-attachments/assets/c5dbcd48-b48f-43f4-ba42-4f9455213d32" />

# 3. Subscription Revenue Comparison
<img width="400" height="133" alt="subscription revenue comparision" src="https://github.com/user-attachments/assets/35c694d5-31d4-428a-9d29-daf86d58f148" />

# Project Report Summary

* Key insights discovered through analysis:

* Subscribers spend more and contribute higher total revenue

* Express shipping is associated with higher purchase amounts

* Discount usage is strongly tied to certain product categories

* Highly rated products do not always align with highest sales volume

* Returning and loyal customers form a significant portion of revenue

* Age groups between 25-40 generate the highest spending

# Tools & Technologies
| Category                 | Tools Used                                     |
| ------------------------ | ---------------------------------------------- |
| Programming              | Python (pandas)                                |
| Database                 | PostgreSQL (pgAdmin)                           |
| SQL concepts             | Window Functions, Grouping, Aggregation, CTEs  |
| Data Cleaning & Modeling | pandas, category grouping, feature engineering |
| Documentation            | Jupyter Notebooks, SQL scripts, MS Word Report |

# Key Outcomes

* Developed an end-to-end data analytics pipeline (Python → SQL → Reporting)

* Identified high-value customer segments and purchasing behaviors

* Built insights to support business decision-making, including:

* Strategic discounting

* Subscription promotion

* Product prioritization

* Customer retention strategies




