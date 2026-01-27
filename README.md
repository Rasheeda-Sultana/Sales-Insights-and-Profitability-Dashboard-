# End-to-End Data Analytics Project  
**Business Problem to Power BI Dashboard**

## Overview
This project demonstrates a complete end-to-end data analytics workflow, covering the full lifecycle from business problem definition to insight delivery through SQL analysis and a Power BI dashboard. The objective was to analyze customer behavior, revenue drivers, and product performance to support data-driven business decisions.

---

## Business Objective
The analysis was performed to:
- Understand customer purchasing behavior
- Evaluate the impact of subscriptions and discounts on revenue
- Identify high-value customer segments
- Analyze demographic contributions to revenue
- Generate actionable insights for marketing and pricing strategies

---

## Data Cleaning & Exploration (Python)
Python was used for data preparation and exploratory data analysis.

Key steps:
- Generated summary statistics for numerical and categorical variables
- Handled missing values using median imputation to minimize outlier impact
- Applied category-level median imputation where applicable
- Converted textual purchase frequency into numerical values
- Standardized column names using snake_case for consistency
- Removed redundant and non-informative columns

---

## SQL Analysis (PostgreSQL)
The cleaned dataset was loaded into PostgreSQL for structured analysis.

Analysis included:
- Revenue analysis by gender and age group
- Subscriber vs non-subscriber spending comparison
- Identification of discount users with above-average spending
- Customer segmentation into new, returning, and loyal customers
- Product ranking within categories using window functions
- Analysis of repeat buyers and subscription adoption
- Discount dependency analysis across products

---

## Key Insights
- Loyal customers contribute the majority of overall revenue
- Young adults are the highest revenue-generating demographic
- Subscribers consistently spend more than non-subscribers
- Certain products depend heavily on discounts to drive sales
- A segment of discount users still spends above average, indicating upsell potential
- Faster delivery options align with higher customer spending

---

## Power BI Dashboard
An interactive Power BI dashboard was created to visualize insights and trends.

Dashboard features:
- Slicers for subscription status, gender, and category
- Revenue and sales analysis by age group and customer segment
- Donut charts, clustered column charts, and KPI cards
- Clean and consistent formatting for clarity and usability

---

## Reporting & Presentation
- Created a detailed project report documenting methodology and findings
- Prepared a concise presentation summarizing key insights for stakeholders
- Focused on clear communication and business impact

---

## Tools & Technologies
- Python (Pandas, NumPy)
- SQL (PostgreSQL)
- Power BI
- GitHub

---

## Repository Structure
