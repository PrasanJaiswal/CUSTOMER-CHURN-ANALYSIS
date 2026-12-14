# OTT Customer Churn Analysis (Python and SQL)

An end to end analysis of customer churn for an OTT streaming platform, built with Python, Pandas and Microsoft SQL Server.

## Project Overview

Customer retention is a major challenge for OTT (Over the Top) streaming platforms. Strong competition, rising subscription costs and shifting viewer preferences all affect how long customers stay.

This project looks at subscription patterns, service complaints, pricing and cancellation behaviour to find what drives churn and to suggest practical ways to keep customers. It covers the full analytics workflow: data extraction, cleaning, feature engineering, exploratory analysis, visualization and business recommendations.

## Business Objectives

1. Identify the key factors associated with customer churn.
2. Compare customer retention across subscription plans.
3. Examine how contract duration relates to churn.
4. Understand the effect of complaints and escalations.
5. Measure the monthly subscription revenue tied to churned customers.
6. Recommend actions to improve retention.

## Tools and Technologies

| Technology | Purpose |
| --- | --- |
| Python | Data processing and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization and correlation analysis |
| Microsoft SQL Server | Data storage and querying |
| SQLAlchemy | Connecting Python to the SQL database |
| Jupyter Notebook | Analysis and documentation |
| Microsoft Excel | Source dataset |

## Dataset

The dataset has three related tables covering customer details, subscriptions and support interactions. They are joined on `customerid`.

| Table | Records | Description |
| --- | --- | --- |
| db_customer | 301 | Customer demographics and location |
| db_subscription | 301 | Plans, pricing and cancellation details |
| db_support | 106 | Complaints, escalations and satisfaction scores |

**Key attributes:** Customer ID, Gender, Location, Subscription Start Date, Subscription Type, Plan Type, Contract Type, Monthly Charges, Cancellation Date, Cancellation Reason, Customer Lifetime Value (CLTV), Churn Score, Customer Satisfaction Score (CSAT), Complaint History, Escalation Status.

## Project Workflow

### 1. Data Extraction

* Connected Microsoft SQL Server to Python using SQLAlchemy.
* Pulled customer, subscription and support data with SQL queries.
* Loaded the results into Pandas DataFrames.

### 2. Data Cleaning

* Filled missing country values using a state to country mapping.
* Standardized inconsistent gender categories.
* Converted date columns to datetime format.
* Removed columns that were not relevant.
* Standardized column names.
* Combined multiple support records into one row per customer.

### 3. Feature Engineering

| Feature | Description |
| --- | --- |
| Churn Flag | Shows whether a customer has cancelled |
| Tenure Days | Length of the customer's subscription |
| Complaint Count | Total complaints raised by each customer |
| Churn Risk | Risk segment based on churn scores |

### 4. Data Integration

* Merged the customer, subscription and support tables using LEFT JOINs.
* Aggregated complaint counts and kept the latest support interaction.
* Built one consolidated customer level dataset.

### 5. Exploratory Data Analysis

* Churn by subscription plan
* Churn by contract type
* Customer tenure
* Revenue
* Complaints and escalations
* Churn by geography
* Customer risk segments
* Correlation analysis
* Pivot tables

## Key Performance Indicators

| KPI | Result |
| --- | ---: |
| Total Customers | 301 |
| Churned Customers | 60 |
| Retained Customers | 241 |
| Overall Churn Rate | 19.93% |
| Customer Retention Rate | 80.07% |
| Average Monthly Charges | 17.78 |
| Monthly Charges of Churned Customers | 947.40 |
| Total Support Complaints | 106 |
| Customers Raising Complaints | 81 |

> Monetary values are in the original dataset's currency units.
>
> Churn is defined as having a cancellation date. The churn rate is the share of customers who cancelled within the dataset, not a monthly churn rate.

## Key Business Insights

### 1. Subscription Plan and Churn

| Plan | Customers | Churned | Churn Rate |
| --- | ---: | ---: | ---: |
| Basic | 63 | 17 | 26.98% |
| Standard | 142 | 29 | 20.42% |
| Premium | 96 | 14 | 14.58% |

**Insight:** Basic plan customers churn the most and Premium customers the least. The Basic churn rate is about 1.85 times the Premium rate.

**Recommendation:** Raise the perceived value of the Basic plan through personalized recommendations, extra benefits and targeted upgrade offers.

### 2. Contract Duration and Churn

| Contract Type | Customers | Churned | Churn Rate |
| --- | ---: | ---: | ---: |
| Monthly | 133 | 56 | 42.11% |
| Annual | 168 | 4 | 2.38% |

**Insight:** Monthly subscribers made up 93.33% of all churned customers, and their churn rate is about 17.7 times that of annual subscribers. Contract length is strongly linked to retention.

**Recommendation:** Test annual plan discounts, loyalty rewards and flexible long term options to encourage longer commitments.

### 3. Main Reasons for Churn

| Cancellation Reason | Customers | Share |
| --- | ---: | ---: |
| Switched to Competitor | 18 | 30.00% |
| Forgot to Cancel Trial | 15 | 25.00% |
| Not Enough Content | 11 | 18.33% |
| Too Expensive | 9 | 15.00% |
| Poor Streaming Quality | 7 | 11.67% |

**Insight:** Switching to a competitor is the top reason, at 30% of all churn. Content gaps and pricing together account for 33.33% of cancellations.

**Recommendation:** Strengthen the content library, communicate more clearly about trial endings, and review pricing against competitors.

### 4. Customer Support and Churn

| Latest Complaint Status | Customers | Churn Rate |
| --- | ---: | ---: |
| Escalated | 46 | 30.43% |
| Not Escalated | 35 | 42.86% |

**Insight:** Customers whose latest complaint was escalated churned less than those whose complaint was not escalated. This deserves a closer look at how well complaints are resolved and the quality of support.

**Recommendation:** Track resolution time, first contact resolution and customer satisfaction after a complaint is closed.

### 5. Revenue Impact

The 60 churned customers represent a combined monthly subscription value of 947.40 currency units. This supports prioritizing retention campaigns by customer value, churn risk and subscription behaviour.

## KPI Calculations

```text
Churn Rate = (Churned Customers / Total Customers) x 100
Retention Rate = 100 minus Churn Rate
Average Monthly Charges (ARPU proxy) = Total Monthly Charges / Total Customers
Monthly Revenue at Risk = Sum of monthly charges of churned customers
```

**Customer tenure**

* Churned customers: Cancellation Date minus Subscription Start Date
* Active customers: Analysis Date minus Subscription Start Date

## SQL Analysis

SQL queries were written to answer these questions:

1. What is the total customer base?
2. How are customers spread across subscription plans?
3. What are the average monthly charges for each plan?
4. Which plan has the highest churn rate?
5. Which five states have the highest churn rates, among states with at least five customers?
6. How can customer and subscription information be combined for analysis?

### Sample Query: Churn Rate by Subscription Plan

```sql
-- Paste your query here
```

## How to Run

1. Clone the repository.
2. Install the required libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `sqlalchemy`.
3. Load the source Excel data into Microsoft SQL Server and update the connection string in the notebook.
4. Open the Jupyter Notebook and run the cells in order.

## Author

[Your Name]
[LinkedIn or GitHub profile link]
