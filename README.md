# Telco Customer Churn — Executive BI Dashboard

Interactive Business Intelligence Dashboard & Customer Churn Analysis

An interactive Power BI dashboard built to analyse customer churn, understand customer behaviour, identify business risks, and provide insights that can support customer retention and revenue decisions.

## Project Overview

Customer churn is an important business problem because losing customers can directly affect revenue and long-term growth.

In this project, I analysed the Telco Customer Churn dataset and transformed the findings into an interactive Power BI dashboard.

The dashboard allows users to:

- Monitor customer churn and retention
- Explore churn across different customer segments
- Identify customer groups with higher churn rates
- Analyse the relationship between services and churn
- Understand the financial impact of customer churn
- Drill down into individual customer information

The goal was to move beyond basic data analysis and build a dashboard that presents the findings in a clear and business-focused way.

## Dataset

- Source: Telco Customer Churn — Kaggle
- Records: 7,043 customers
- Original columns: 21+
- Data includes: Customer demographics, account information, contract details, subscribed services, payment methods, billing information, tenure, and churn status

## Data Preparation

Before building the dashboard, I cleaned and prepared the dataset for analysis.

Key preparation steps included:

- Corrected 11 blank TotalCharges values for new customers with 0 months of tenure by replacing them with 0
- Created a SeniorCitizen Label column with Yes/No values for easier reporting
- Checked for duplicate customer records and confirmed 7,043 unique customer IDs
- Created a Tenure Group column:
  - 0–12 months
  - 13–24 months
  - 25–48 months
  - 49+ months
- Preserved the No Internet Service and No Phone Service categories for accurate service-level analysis

## Dashboard Pages

### 1. Executive Overview

The main dashboard page provides a quick overview of the company's customer churn situation.

It includes:

- 6 KPI cards
- Churn vs. retained customers
- Retention gauge against an 80% target
- Churn trend by customer tenure
- Overall customer and revenue metrics

### 2. Customer Insights

This page focuses on understanding which customer groups are more likely to churn.

It includes:

- Churn by contract type
- Churn by senior citizen status
- Payment method vs. churn analysis
- Interactive filters for Contract, Internet Service, Payment Method, and Tenure Group

### 3. Service & Churn

This page analyses the relationship between customer services and churn.

It includes:

- Service adoption analysis
- Churn by Internet Service type
- Monthly Charges vs. Tenure analysis
- Service-level comparisons

### 4. Revenue Analysis

This page focuses on the financial impact of customer churn.

It includes:

- Revenue by contract type
- Revenue lost from churn
- Monthly Charges vs. Total Charges
- Customer revenue decomposition tree

### 5. Customer Detail

A supporting drill-through page that allows users to move from high-level analysis to individual customer records.

Users can drill into customer-level information based on selected filters and return to the main dashboard using the reset-filters bookmark.

## DAX Measures

I created DAX measures to support the dashboard KPIs and analysis, including:

- Total Customers
- Total Churned Customers
- Churn Rate
- Retention Rate
- Average Monthly Revenue
- Average Tenure
- Revenue Lost
- Estimated Customer Lifetime Value

## Dashboard Interactivity

To make the dashboard easier to explore, I added:

- 4 synced slicers
- Page navigation buttons
- Drill-through functionality
- Reset-filters bookmark
- Interactive tooltips
- Decomposition tree
- Cross-filtering between visuals

The navigation buttons allow users to move between the main dashboard pages without relying only on the Power BI page tabs.

## Key Findings

Some of the main findings from the analysis were:

- The overall churn rate is 26.54%, with 1,869 out of 7,043 customers having churned.
- Month-to-month contract customers account for the majority of churn, making this one of the biggest customer retention risks.
- Churn is heavily concentrated among newer customers, particularly within the first 12 months.
- Fiber optic customers have a higher churn rate compared with DSL and customers without internet service.
- Customers using electronic checks have a noticeably higher churn rate than customers using automatic payment methods.
- Customer churn represents an estimated $139.13K in monthly revenue lost.

## Business Recommendations

Based on the analysis, the following areas could be considered:

1. Improve early customer retention by focusing on customers during their first year.
2. Reduce month-to-month churn by creating incentives for customers to move to longer-term contracts.
3. Investigate the fiber optic customer experience to understand the reasons behind the higher churn rate.
4. Encourage automatic payment methods where appropriate, particularly among customers currently using electronic checks.
5. Monitor revenue impact alongside churn so that retention efforts can prioritise customers and segments with greater financial value.

## Tools Used

- Power BI
- DAX
- Power Query
- Microsoft Excel
- Data Visualization
- Business Intelligence

## Project Workflow

The project followed a practical data analytics workflow:

Data Cleaning → Data Preparation → Data Analysis → DAX → Data Visualization → Dashboard Design → Interactivity → Business Insights → Recommendations

## Deliverables

- Power BI Dashboard (`.pbix`)
- Dashboard Screenshots
- Executive Insights Report
- Project README

## Author

Adeleke Jubril Adedeji

Data Analyst

[LinkedIn](https://www.linkedin.com/in/jubril-adeleke-41bab8241)

[GitHub](https://github.com/Jubbic)
