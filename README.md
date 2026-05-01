# Predicting Employee Attrition: A Machine Learning Approach for Salifort Motors

## Project Overview
The HR department at Salifort Motors is seeking to improve employee satisfaction and reduce turnover. This project analyzes survey data from ~15,000 employees to identify the key drivers of attrition and build a predictive model to identify employees most likely to depart.

## Business Problem
High employee turnover is costly and disruptive. The goal is to develop a machine learning model to predict employee churn ("left") and provide actionable, data-driven recommendations to leadership to increase retention.

## Data Summary
The dataset contains 14,999 rows and 10 variables, including:
* **Target Variable**: `left` (Binary: 0 for stayed, 1 for left)
* **Key Features**: Satisfaction level, last evaluation, number of projects, average monthly hours, and tenure.

## Technical Methodology
1. **Data Cleaning**: Renamed columns to snake_case, handled duplicates (dropped 3,008 redundant rows), and investigated outliers in tenure.
2. **Exploratory Data Analysis (EDA)**: Identified leaver profiles, specifically "Burnout" (high hours/low satisfaction) and "Underutilized" groups.
3. **Modeling**: Developed a **Decision Tree Classifier** optimized via `GridSearchCV` to balance precision and recall.

## Key Results
* **Model Performance**: The tuned model achieved **98% Accuracy** and a **0.95 F1-score**.
* **Primary Drivers**: `satisfaction_level` was the strongest predictor, followed by `last_evaluation` and `number_project`.
* **The 4-Year Peak**: Attrition risk significantly increases for employees reaching the 4-year tenure mark.

## Recommendations
1. **Workload Management**: Limit project assignments to 5 or fewer to prevent burnout.
2. **Performance Check-ins**: Pay special attention to high-performers at the 4-year mark who have not received promotions.
3. **Retention Focus**: Use a satisfaction threshold of 0.46 as an early-warning metric for HR intervention.
