# HR Attrition Analytics - EDA Report

## Introduction

Employee attrition is a critical challenge for organizations as it leads to increased recruitment costs, loss of experienced employees, and reduced productivity. This project focuses on analyzing HR data to identify patterns, trends, and key factors that influence employee attrition.

The dataset includes employee demographics, job-related attributes, compensation details, and employment history. The main objective of this analysis is to uncover insights that can help improve employee retention and support data-driven decision-making.

## Objective

- Identify key factors contributing to employee attrition  
- Perform exploratory data analysis (EDA) to discover patterns and trends  
- Understand relationships between salary, tenure, job role, and attrition  
- Provide actionable insights for improving employee retention  


## Dataset Overview

The dataset contains employee-level information with features such as:

- **Demographics:** Age, Gender, Education  
- **Job Information:** Department, Job Role, Job Level  
- **Compensation:** Monthly Income  
- **Experience:** Years at Company, Years in Current Role  
- **Target Variable:** Attrition (Yes/No)  

This dataset enables a multi-dimensional analysis of workforce behavior and attrition patterns.


## Data Cleaning & Preparation

- Removed constant columns: `EmployeeCount`, `Over18`, `StandardHours`  
- Handled inconsistent values (e.g., `TravelRarely` → `Travel_Rarely`)  
- Dropped missing values  
- Removed duplicate records  
- Created derived features:
  - Income Level (Low, Medium, High)  
  - Age Groups  
  - Tenure Groups  

These steps ensured the dataset is clean, consistent, and ready for analysis.


## Exploratory Data Analysis (EDA)

### Univariate Analysis

- **Age Distribution:** Most employees fall between 25–40 years  
- **Income Distribution:** Skewed towards lower and mid-income groups  
- **Department:** Majority in Research & Development  
- **Job Role:** Uneven distribution across roles  


### Bivariate Analysis

#### Attrition vs Income
- Higher attrition observed among low-income employees  
- High-income employees show better retention  

#### Attrition vs Years at Company
- Employees with shorter tenure are more likely to leave  
- Attrition decreases as tenure increases  

#### Attrition vs Age
- Younger employees show higher attrition  
- Older employees tend to stay longer  

#### Attrition vs Job Role
- Sales roles have higher attrition  
- Managerial roles show lower attrition  

#### Attrition vs OverTime
- Employees working overtime are more likely to leave  
- Indicates workload and work-life balance issues  


## Key Insights

-  **Low income is a major driver of attrition**  
-  **Early-stage employees are at higher risk of leaving**  
-  **Younger employees show higher turnover**  
-  **Sales-related roles experience higher attrition**  
-  **Overtime significantly increases attrition risk**  


## Power BI Dashboard Summary

An interactive Power BI dashboard was created to visualize key insights:

- Displays KPIs such as attrition rate, average salary, and employee count  
- Allows filtering by department for deeper analysis  
- Highlights attrition trends across:
  - Age groups  
  - Salary levels  
  - Job roles  
  - Years at company  

The dashboard helps identify high-risk employee segments and supports decision-making.


## Business Recommendations

- Improve compensation for low-income employees  
- Strengthen onboarding and engagement for new employees  
- Reduce excessive overtime and promote work-life balance  
- Focus retention strategies on high-risk job roles  
- Provide clear career growth opportunities  


## Conclusion

This analysis shows that employee attrition is influenced by multiple factors such as income, tenure, age, job role, and workload. By addressing these factors, organizations can significantly improve employee retention.

The combination of EDA and Power BI visualization provides a strong foundation for making data-driven HR decisions and building a more stable workforce.