# Customer Cohort Churn Analytics

Customer churn analysis using Python, Pandas and Power BI to identify customer segments associated with higher churn and explore potential retention opportunities.

## Project Overview

Customer churn is an important business problem because losing existing customers can affect revenue and long-term growth.

In this project, I analysed a telecommunications customer dataset to understand:

- How widespread customer churn is
- Whether customer tenure is associated with churn
- How churn varies across contract types
- Which payment methods show higher churn
- Whether service and support characteristics reveal additional patterns
- What these patterns could mean for customer retention

The project combines **Python and Pandas** for data preparation and exploratory analysis with **Power BI** for dashboard development and business-focused visualization.

---

## Business Questions

The analysis focused on the following questions:

1. What is the overall customer churn rate?
2. Does customer tenure relate to churn?
3. How does churn differ by contract type?
4. Which payment methods are associated with higher churn?
5. Are there particular service combinations associated with higher churn?
6. What could these patterns mean for customer retention?

---

## Dataset

The dataset contains:

- **7,043 customer records**
- **21 columns**
- Customer demographic information
- Services and subscription information
- Contract details
- Payment methods
- Billing information
- Customer tenure
- Churn indicator

Each row represents an individual customer.

---

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Power BI
- Data Visualization
- Exploratory Data Analysis
- Business Analytics

---

## Analysis Workflow

The project followed a simple analytics workflow:

**Raw Data → Data Preparation → Exploratory Analysis → Churn Segmentation → Visualization → Business Insights**

### 1. Data Preparation

I first reviewed the dataset structure, data types and missing values and prepared the relevant fields for analysis.

### 2. Exploratory Analysis

Using Python and Pandas, I calculated and compared churn rates across different customer groups.

### 3. Churn Segmentation

I explored churn across factors including:

- Tenure
- Contract type
- Payment method
- Technical support
- Customer service characteristics

### 4. Visualization

The main patterns were visualized and then presented through an interactive Power BI dashboard.

---

## Key Findings

### Overall Churn

The overall customer churn rate was:

**26.54%**

### Early-Tenure Customers

Customers in the **0–12 month tenure group** had the highest churn rate:

**47.44%**

This suggests that the early stage of the customer relationship may be an important period for retention efforts.

### Contract Type

Month-to-month customers showed substantially higher churn:

**42.71%**

In comparison, customers on two-year contracts showed:

**2.83%**

This highlights a strong relationship between contract structure and observed churn.

### Tech Support

Among Fiber Optic customers, those without Tech Support showed:

**49.37% churn**

This suggests that customer support and service experience may be relevant factors to investigate further.

### Payment Method

Electronic check customers had the highest churn among the payment methods analysed.

---

## Power BI Dashboard

The Power BI dashboard brings the main findings together and provides a visual overview of customer churn patterns.

The dashboard includes:

- Overall customer churn
- Average monthly charges
- Average customer tenure
- Churn by tenure cohort
- Churn by payment method
- Churn by Tech Support
- Churn by contract type
- Churn by monthly charge band

![Customer Cohort & Churn Analytics Dashboard](customer-churn-dashboard.png)

---

## Business Implications

The analysis suggests that churn is not evenly distributed across customers.

Newer customers and month-to-month customers showed substantially higher churn than longer-tenure and longer-contract customers.

Based on these patterns, potential areas for further business investigation include:

- Strengthening early-stage customer engagement
- Understanding why month-to-month customers leave
- Developing targeted retention strategies for high-risk segments
- Investigating the role of technical support in customer retention
- Using customer characteristics to prioritize retention efforts

These findings should be treated as exploratory patterns rather than proof of causation.

---

## Project Structure

```text
Customer_Cohort_Churn_Analytics/
│
├── Customer_Cohort_Churn_Analytics.ipynb
├── customer-churn-dashboard.png
├── Customer_Cohort_Churn_Analytics.pbix
├── README.md
└── ...
