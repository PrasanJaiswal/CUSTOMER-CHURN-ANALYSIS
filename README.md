      OTT CUSTOMER CHURN ANALYSIS (PYTHON AND SQL)


PROJECT OVERVIEW

Customer retention is a major challenge for OTT (Over the Top) streaming platforms. Strong competition, rising subscription costs and shifting viewer preferences all affect how long customers stay.

This project looks at subscription patterns, service complaints, pricing and cancellation behaviour to find what drives churn and to suggest practical ways to keep customers. It covers the full analytics workflow: data extraction, cleaning, feature engineering, exploratory analysis, visualization and business recommendations.


BUSINESS OBJECTIVES

1. Identify the key factors associated with customer churn.
2. Compare customer retention across subscription plans.
3. Examine how contract duration relates to churn.
4. Understand the effect of complaints and escalations.
5. Measure the monthly subscription revenue tied to churned customers.
6. Recommend actions to improve retention.


TOOLS AND TECHNOLOGIES

Python: data processing and analysis
Pandas: data cleaning and manipulation
NumPy: numerical operations and feature engineering
Matplotlib: data visualization
Seaborn: statistical visualization and correlation analysis
Microsoft SQL Server: data storage and querying
SQLAlchemy: connecting Python to the SQL database
Jupyter Notebook: analysis and documentation
Microsoft Excel: source dataset


DATASET DESCRIPTION

The dataset has three related tables covering customer details, subscriptions and support interactions. They are joined on the column customerid.

db_customer (301 records): customer demographics and location
db_subscription (301 records): plans, pricing and cancellation details
db_support (106 records): complaints, escalations and satisfaction scores

Key attributes: Customer ID, Gender, Location, Subscription Start Date, Subscription Type, Plan Type, Contract Type, Monthly Charges, Cancellation Date, Cancellation Reason, Customer Lifetime Value (CLTV), Churn Score, Customer Satisfaction Score (CSAT), Complaint History, Escalation Status.


PROJECT WORKFLOW

1. Data Extraction
Connected Microsoft SQL Server to Python using SQLAlchemy, pulled customer, subscription and support data with SQL queries, and loaded the results into Pandas DataFrames.

2. Data Cleaning
Filled missing country values using a state to country mapping.
Standardized inconsistent gender categories.
Converted date columns to datetime format.
Removed columns that were not relevant.
Standardized column names.
Combined multiple support records into one row per customer.

3. Feature Engineering
Churn Flag: shows whether a customer has cancelled
Tenure Days: length of the customer's subscription
Complaint Count: total complaints raised by each customer
Churn Risk: risk segment based on churn scores

4. Data Integration
Merged the customer, subscription and support tables using LEFT JOINs. Complaint counts were aggregated and the latest support interaction was kept, giving one consolidated customer level dataset.

5. Exploratory Data Analysis
Churn by subscription plan
Churn by contract type
Customer tenure
Revenue
Complaints and escalations
Churn by geography
Customer risk segments
Correlation analysis
Pivot tables


KEY PERFORMANCE INDICATORS

Total Customers: 301
Churned Customers: 60
Retained Customers: 241
Overall Churn Rate: 19.93%
Customer Retention Rate: 80.07%
Average Monthly Charges: 17.78
Total Support Complaints: 106
Customers Raising Complaints: 81

Monetary values are in the original dataset's currency units.

Churn is defined as having a cancellation date.
