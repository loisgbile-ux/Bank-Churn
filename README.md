# Churn Matrics Analysis
### Project Overview:
Customer churn is a major challenge in the banking industry, as acquiring new customers is significantly more expensive than retaining existing ones.
This project analyzes a Bank Churn dataset to identify key factors that influence customer attrition and provide actionable insights to improve customer retention.

The analysis focuses on customer demographics, account information, and engagement behavior to understand why customers leave the bank.
### Objectives
The main goals of this project are to:

Calculate overall and segment-level churn rate

Identify demographic and behavioral factors driving churn

Analyze churn patterns by credit score, age, geography, tenure, and product usage

Provide data-driven recommendations to reduce churn

Demonstrate skills in data cleaning, EDA, SQL/Power BI analysis, and documentation
### Data Source
Its a public dataset that contains customer-level banking information collected for churn analysis.

Tables Used
1. Bank_Customer
   
|ColumnName|Description|
|----------|------------|
|CustomerId|Uniquecustomer identifier|
|Surname |Customer surname|
|CreditScore|Customer credit score|
|Geography|Customer country|
|Gender|Customer gender|
|Age|Customer age|
|Tenure|Number of years with the bank|
|EstimatedSalary|Estimated annual salary|
|IsActiveMember|Whether customer is an active member (1 = Yes, 0 = No)|
|NumOfProducts|Number of bank products used|
|Exited Churn flag|(1 = Churned, 0 = Retained)|


2. Account_Info

|Column Name|Description|
|---------------|------------|
|CustomerId|Unique customer identifier|
|Balance|Account balance|
|NumOfProducts|Number of bank products used|
|HasCrCard|Whether customer has a credit card (1 = Yes, 0 = No)|
|IsActiveMember|Whether customer is an active member (1 = Yes, 0 = No)|
|Exited|Churn flag (1 = Churned, 0 = Retained)|

### Tools
Power BI Desktop – Data modeling, DAX measures, dashboards

Power Query Editor – Data cleaning and transformation

GitHub – Version control and project documentation

Excel/CSV – Raw data storage
### Data Cleaning/preparation phase
The following steps were applied:

Removed duplicate records using CustomerId

Handled missing values in Age, City, and Surname

Converted data types (e.g., Balance → Decimal, Exited → Boolean, Tenure →Whole number, NumOfProduct → whole Number)

Created derived columns:

Age Groups (18–24, 25–34, 35–44, 45–54, 55+)

Credit Score Bands (Low, Medium, High)

Balance category (Zero Balance, Low Balance, Average Balance and High Balance)

Churn status (Churn or Active)

Tenure group(<1year, 1-2years, 3-4years, 5-9years and 10+)

Product count category(1, 2. 3.4+)

Ensured consistent column naming across tables

Handled data inconsistent on balance column
### Exploratory Data Analysis (EDA)
#### Key EDA Questions

-What is the overall churn rate?

-Which country has the highest churn rate?

-How does churn vary by:

-Age group

-Credit score range

-Number of products

-Active membership status

-Account balance

#### EDA Techniques Used

Summary statistics

Group-by aggregations

Churn rate calculations

Visualizations (bar charts, stacked bars, KPI cards)

 #### Key Metrics & Calculations
Churn Rate Formula
Churn Rate = (Number of churned customers / Total customers) × 100

Retention Rate Formula
Retention Rate = 100 − Churn Rate

#### Additional KPIs

-Average balance of churned vs retained customers

-Churn rate by geography

-Churn rate by activity status

-Customer distribution by credit score band
### Dashboard Overview 

<img width="1015" height="522" alt="ChurnMatrics Dashboard" src="https://github.com/user-attachments/assets/2149ef34-180a-42cf-9660-4f203a80a206" />

The Power BI dashboard includes:

KPI Cards: Total Customers, Churn Rate, Retention Rate

Bar Charts: Churn by Geography, Age Group, Credit Score Band

Stacked Charts: Active vs Inactive customers by churn status

Filters/Slicers: Geography, Gender, Age Group

### Key Insights

Customers with low credit scores show a higher churn tendency

Inactive members churn significantly more than active members

Certain countries exhibit higher churn rates, indicating regional issues

Customers with only one product are more likely to churn

Middle-aged customers (35–54) show higher churn than younger customers

### Recommendations

Introduce loyalty programs for inactive customers

Offer tailored financial products to low credit score segments

Improve engagement strategies in high-churn regions

Encourage cross-selling to customers with only one product

Use early-warning churn indicators for proactive retention

### Repository Structure
bank-churn-analysis/

│
├── data/

│   ├── raw/

│   └── cleaned/


│
├── powerbi/

│   └── Bank_Churn_Dashboard.pbix


│
├── screenshots/

│   └── dashboard_overview.png


│
├── README.md

#### Author

Gbile Nguevese Lois

Data Analyst | Power BI | SQL | Data Storytelling
