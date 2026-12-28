# Customer Shopping Behavior Analysis

This project explores shopping patterns across 3,900 customer records using Python, PostgreSQL and Power BI. It looks at purchase amounts, product categories, subscriptions and discount usage.

## Tools

- Python (pandas) for data preparation and exploration
- PostgreSQL for querying and comparing customer groups
- Power BI for the interactive dashboard

## Dashboard

![Customer Behavior Dashboard](images/dashboard.png)

## Key findings

- The average purchase amount was **$59.76**.
- **Clothing** was the largest category, with 1,737 records.
- **1,053 of 3,900** customers (27%) had a subscription.
- **1,677 records** showed a discount applied.

These figures describe the dataset and do not establish that discounts or subscriptions caused changes in spending.

## Data

Source: [Customer Shopping Trends Dataset on Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset). Purchase amounts are in USD.

## Running the analysis

1. Download the CSV from the dataset source.
2. Use the Python notebook to prepare and explore the data.
3. Connect to your local PostgreSQL database and run the SQL queries.
4. Open the Power BI report and update its data connection if needed.

The notebook prompts for the PostgreSQL password at runtime.
