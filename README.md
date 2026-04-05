# Banking Customer Subscription Analysis
-Solo Project-
This project demonstrates my abilty to perform statistical analysis, segment customrer data, and evaluate business problems, using Excel. 

## Overview
This project analyzes customer data from a retail bank to understand what factors influence whether a customer subscribes to a financial product. The analysis focuses on customer demographics, job classification, and behavioral data to identify patterns in subscription behavior.

## Business Problem
The bank is running marketing campaigns but lacks clear insight into which customers are most likely to subscribe. Without this understanding, marketing efforts may be inefficient and miss high-potential customers.

## Objective
The goal of this project was to:
- Analyze relationships between age, job type, and subscription outcomes
- Evaluate whether customer demographics can predict subscription behavior
- Provide data-driven recommendations for customer targeting

## Key Business Questions
- Are certain age groups more likely to subscribe?
- Does job classification impact subscription rates?
- Does marital status influence customer behavior?
- Can customer characteristics reliably predict subscription outcomes?

## Tools & Technologies
- Excel (Pivot Tables, Regression Analysis, Descriptive Statistics)
- Data Cleaning & Transformation
- Data Visualization (Charts & Pivot Tables)

## Data
The dataset includes 10,000 customer records with variables such as:
- Age
- Job Type (Blue-collar, White-collar, etc.)
- Marital Status
- Account Balance
- Loan Status
- Contact & Campaign Data
- Subscription Outcome (Target Variable)

## Analysis
- Created age groups using conditional logic (IFS function)
- Performed descriptive statistical analysis (mean, skewness, kurtosis)
- Built pivot tables to analyze subscription rates across segments
- Conducted regression analysis to evaluate predictive relationships
- Compared subscription rates across age groups, job types, and marital status

## Key Insights
- Only **40.16% of customers subscribed**, meaning the majority (~60%) did not
- Customers aged **30–38 showed the highest likelihood of subscribing**
- **Retired and student customers had the highest subscription rates (~51.28%)**
- **Single individuals were the least likely to subscribe**
- Age was the **only statistically significant predictor** in regression analysis (p < 0.001)
- Job type and marital status were **not statistically significant predictors**
- The regression model had a very low explanatory power (**R² ≈ 0.46%**), meaning most variation in subscription behavior is explained by other factors

## Business Impact
This analysis suggests:
- Targeting **specific age groups (30–38)** could improve campaign performance
- Demographics alone are **not strong predictors**, so additional behavioral data is needed
- Marketing strategies should incorporate more advanced segmentation beyond basic demographics
- There is an opportunity to improve targeting efficiency and reduce wasted outreach
