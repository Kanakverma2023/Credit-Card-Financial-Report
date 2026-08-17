<img width="1365" height="780" alt="Transaction" src="https://github.com/user-attachments/assets/60bf568f-6f60-4f20-98d2-e30224ab6211" /># 💳 Credit Card Customer & Transaction Analysis

Designed an interactive **Credit Card Analytics Power BI dashboard** to analyze customer behavior, transaction performance, revenue, credit utilization, card categories, and customer demographics.

The dashboard transforms prepared credit card data into interactive visual reports, helping stakeholders monitor key performance indicators, understand customer segments, evaluate transaction trends, and support data-driven business decisions.

---

## 📊 Dashboard Previews

1. **Credit Card Customer Report**  
   Provides an overview of customer demographics, revenue contribution, income, and customer segmentation.
   
   <img width="1358" height="776" alt="Customer_Report" src="https://github.com/user-attachments/assets/fce90d23-53e3-4738-85b6-aeb83454499e" />


3. **Credit Card Transaction Report**  
   Focuses on transaction performance, revenue, card categories, expenditure types, customer jobs, education levels, and transaction channels.

   <img width="1365" height="780" alt="Transaction" src="https://github.com/user-attachments/assets/47024beb-64f0-4f21-989c-9215ce9520e4" />


5. **Credit Risk & Card Performance**  
   Evaluates card utilization, delinquency, activation, credit limits, and revolving balances.

   <img width="1364" height="788" alt="Credit Risk   Card Performance" src="https://github.com/user-attachments/assets/7cc595ef-1c68-4b17-8f8d-94322e992af2" />

---

## 📌 Project Overview

This project is an interactive Power BI dashboard developed to analyze credit card customer and transaction data.

### Insights Covered
* Customer demographics
* Credit card categories
* Revenue and transaction performance
* Customer income, occupation, and education level
* Marital status and expenditure behavior
* Transaction channels
* Credit utilization and delinquency
* Card activation rates, credit limits, and revolving balances

The dashboard contains **three interactive report pages**, each focusing on a different area of credit card business performance to demonstrate how Power BI can transform business data into actionable insights.

---

## 🎯 Business Problem Statement

Credit card companies generate large amounts of customer and transaction data. Without effective reporting and analysis, it is difficult to understand customer behavior, identify high-value segments, monitor card performance, and evaluate credit usage.

This dashboard helps answer key business questions:
* Which credit card categories generate the highest revenue?
* Which customer segments contribute the most revenue?
* Which transaction channels are most frequently used?
* Which customer occupations generate the highest revenue?
* How does revenue vary across education levels?
* Which card categories have the highest credit utilization?
* What is the overall delinquency and activation rate?
* How are credit limits distributed across card categories?
* Which card categories have the highest revolving balance?
* How does transaction performance change across quarters?

---

## 🎯 Project Objectives

The main objective is to convert credit card customer and transaction data into actionable business insights using Power BI by:
* Analyzing customer behavior and demographics
* Measuring revenue and transaction performance
* Comparing credit card categories and spending patterns
* Evaluating credit utilization, delinquency, and activation rates
* Analyzing credit limits and revolving balances
* Identifying high-performing customer segments to support data-driven decisions

---

## 📁 Dataset

The project uses a prepared **Credit Card Customer and Transaction Dataset**.

### Key Data Fields
* `Customer ID`
* `Card Category`
* `Gender`
* `Age Group`
* `Customer Job`
* `Education Level`
* `Marital Status`
* `Income`
* `Revenue`
* `Interest`
* `Transaction Amount`
* `Transaction Count`
* `Expenditure Type`
* `Transaction Channel`
* `Credit Limit`
* `Revolving Balance`
* `Credit Utilization`
* `Delinquency`
* `Activation`
* `Week Start Date`
* `Quarter`

---

## 🧹 Data Preparation & Modeling

### Prepared Data
The dataset was structured prior to importing into Power BI to ensure:
* Consistent data formats and appropriate data types
* Standardized categorical values
* Removal of duplicates and proper handling of missing values
* Reliable field names and values for analysis

### Power BI Data Modeling
After importing, the data development process included:
* Structuring the analytical data model and establishing relationships
* Creating custom DAX measures and calculations
* Generating customer segmentation fields
* Preparing quarter/date-based analysis and dynamic filters
* Designing visuals tailored to business requirements

---

## 🧮 DAX & KPI Development

DAX was used in Power BI to create core business metrics, dynamic KPIs, and demographic buckets:

* **Revenue**
* **Total Interest**
* **Total Income**
* **Total Transaction Amount**
* **Total Transaction Count**
* **Total Credit Limit**
* **Total Revolving Balance**
* **Average Credit Utilization**
* **Delinquency Rate**
* **Activation Rate**
* **Average Customer Satisfaction Score**
* **Current Week Revenue**
* **Previous Week Revenue**
* **Week-over-Week Revenue Growth (`wow_revenue`)**
* **`AgeGroup` (Calculated Column)**
* **`IncomeGroup` (Calculated Column)**

---

## 📊 Dashboard Features

### 1. 👥 Credit Card Customer Report
Provides an overview of customer demographics, revenue contribution, income, and customer characteristics.

* **Key KPIs:**
  * **Total Revenue:** $57M
  * **Total Interest:** $8M
  * **Total Income:** $588M
  * **Customer Satisfaction Score:** 3.19
* **Visualizations:** Revenue vs Gender, Age Group Analysis, Customer Job Analysis, Top 5 States, Salary Group, Dependent Count, Marital Status, Education Level, Customer Job Revenue Table.
* **Customer Segmentation:** Analyzed by Gender, Age Group, Salary Group, Occupation, Education, Marital Status, Dependent Count, and State.

### 2. 💳 Credit Card Transaction Report
Focuses on transaction-level performance and channel contribution.

* **Key KPIs:**
  * **Total Revenue:** $57M
  * **Total Interest:** $8M
  * **Transaction Amount:** $46M
  * **Transaction Count:** 667K
* **Visualizations:** Quarterly Revenue & Transaction Count, Revenue by Card Category, Revenue by Expenditure Type, Revenue by Education Level, Revenue by Customer Job, Revenue by Transaction Channel, Customer Acquisition Cost, Card Category Performance Table.
* **Transaction Channels:** Compares revenue generated through **Swipe**, **Chip**, and **Online** channels.

### 3. 📈 Credit Card Analysis
Focuses on credit behavior and card-level performance metrics.

* **Key KPIs:**
  * **Delinquent Rate:** 6.06%
  * **Activation Rate:** 57.46%
  * **Average Credit Utilization:** 27.45%
  * **Total Revolving Balance:** $11.98M
  * **Total Credit Limit:** $88.96M
* **Visualizations:** Delinquency by Card Category, Activation by Card Category, Utilization by Card Category, Credit Limit vs Revolving Balance, Card Category Performance Table.
* **Card Categories Analyzed:** Blue, Silver, Gold, Platinum.

---

## 🎛️ Interactive Features

* **Filters & Slicers:** Quarter Selection, Week Start Date, Gender, Income Category, Card Category
* **Interactive Reporting:** Dynamic Slicers, Cross-filtering, Dynamic KPI Cards, Comparative and Date-based Analysis

---

## 🔎 Key Insights

### 👥 Customer Insights
* **Businessmen** generated the highest revenue among all customer job categories.
* Customers in the **21–25 age group** showed high transaction activity.
* **Graduate-level** customers contributed a significant share of total revenue.
* **Texas, New York, and California** led in state-level revenue contribution.

### 💳 Transaction Insights
* **Blue cards** generated the highest revenue among card categories.
* **Swipe transactions** contributed the highest revenue among transaction channels.
* **Bills** generated the highest revenue among expenditure categories.
* Quarterly revenue remained consistent, with transaction activity peaking in **Q4**.

### 📈 Credit Card Insights
* **Overall Delinquent Rate:** 6.06%
* **Overall Activation Rate:** 57.46%
* **Average Credit Utilization:** 27.45%
* **Blue cards** accounted for the highest credit limit, revolving balance, and credit utilization.

---

## 💡 Business Recommendations

1. **Target High-Value Segments:** Focus marketing efforts on high-revenue customer demographics (occupation, education, age group).
2. **Strengthen Blue Card Offerings:** Capitalize on the Blue card segment through retention and cross-selling campaigns.
3. **Monitor Credit Utilization & Delinquency:** Use utilization and delinquency trends (6.06%) to refine credit-risk management strategies.
4. **Boost Card Activation:** Implement onboarding campaigns to increase the current 57.46% activation rate.
5. **Optimize Transaction Channels:** Enhance the transaction experience for swipe payments, as it remains the primary revenue driver.

---

## 🧠 Skills Demonstrated

* Power BI & DAX
* Data Modeling & KPI Development
* Data Visualization & Interactive Reporting
* Customer Segmentation & Transaction Analysis
* Credit Card Analytics & Business Intelligence
* Data Storytelling

---

## 📚 What I Learned

* Structuring analytical data models in Power BI
* Writing dynamic DAX measures for core business KPIs
* Analyzing credit risk metrics (utilization, delinquency, activation)
* Designing intuitive, interactive UI layout for reports
* Translating raw data into actionable business recommendations

---

## 📂 Project Structure

```text
Credit_Card_Financial_Report/
│      
├── README.md                         
├── Screenshots/                      
│   ├── customer_report.png
│   ├── transaction_report.png
│   └── credit_card_analysis.png
└── Data/
|   ├── credit_card.png
    └── customer.png

