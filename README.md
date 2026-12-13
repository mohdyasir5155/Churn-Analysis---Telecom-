![Churn Analysis Cover](Img/Churn_Analysis_Cover.png)

# Telecom Customer Churn Analysis

**End-to-end data analytics project: SQL Server (ETL and data cleaning) and Power BI (interactive dashboard) to identify why telecom customers leave and where retention efforts should focus.**

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0C7A6E)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Tools and Technologies](#tools-and-technologies)
5. [Project Workflow](#project-workflow)
6. [Data Cleaning and Transformation (SQL)](#data-cleaning-and-transformation-sql)
7. [Dashboard](#dashboard)
8. [Key Insights](#key-insights)
9. [Recommendations](#recommendations)
10. [Author](#author)

---

## Project Overview

Customer churn is one of the most expensive problems in the telecom industry, because acquiring a new customer costs far more than retaining an existing one. This project analyses a customer dataset of **6,418 telecom subscribers across 22 Indian states** to understand who is churning, why they are churning, and which customer segments are most at risk.

The pipeline covers the full analyst workflow: raw CSV, staging table, data profiling, null handling, production table, reporting views, and a Power BI dashboard built for business stakeholders.

| Metric | Value |
|---|---|
| Total Customers | 6,418 |
| New Joiners | 411 |
| Churned Customers | 1,732 |
| **Overall Churn Rate** | **27.0%** |
| Revenue from Churned Customers | approx. 3.41M (17.5% of total revenue) |

---

## Business Problem

The business needs answers to the following questions:

- What is the overall churn rate, and how is it distributed across demographics, geography and tenure?
- Which contract types, services and payment methods are associated with higher churn?
- Why do customers leave (competitor, price, dissatisfaction, support attitude)?
- Which customer segments should the retention team prioritise?

---

## Dataset

- **Source file:** `Customer_Data.csv`
- **Size:** 6,418 rows and 32 columns
- **Grain:** one row per customer
- **Target variable:** `Customer_Status` (`Stayed`: 4,275, `Churned`: 1,732, `Joined`: 411)

| Category | Columns |
|---|---|
| Demographics | `Customer_ID`, `Gender`, `Age`, `Married`, `State` |
| Account | `Number_of_Referrals`, `Tenure_in_Months`, `Value_Deal`, `Contract`, `Paperless_Billing`, `Payment_Method` |
| Services | `Phone_Service`, `Multiple_Lines`, `Internet_Service`, `Internet_Type`, `Online_Security`, `Online_Backup`, `Device_Protection_Plan`, `Premium_Support`, `Streaming_TV`, `Streaming_Movies`, `Streaming_Music`, `Unlimited_Data` |
| Financial | `Monthly_Charge`, `Total_Charges`, `Total_Refunds`, `Total_Extra_Data_Charges`, `Total_Long_Distance_Charges`, `Total_Revenue` |
| Churn details | `Customer_Status`, `Churn_Category`, `Churn_Reason` |

---

## Tools and Technologies

| Layer | Tool | Purpose |
|---|---|---|
| Database | Microsoft SQL Server (T-SQL) | Staging, profiling, cleaning, production table, views |
| Visualisation | Power BI Desktop | Interactive dashboard, DAX measures, slicers |
| Data Source | CSV | Raw customer data |
| Version Control | Git and GitHub | Project hosting |

---

## Project Workflow

```
Customer_Data.csv
      |
      v
stg_Churn            (staging table: raw data loaded as-is)
      |
      |  Data profiling: distributions, revenue split, NULL audit
      v
prod_Churn           (production table: NULLs handled with business-rule defaults)
      |
      +--> vw_ChurnData   (Stayed + Churned customers)
      +--> vw_JoinData    (newly joined customers)
                |
                v
          Power BI Dashboard
```

---

## Data Cleaning and Transformation (SQL)

All SQL is documented in `SQL_Queries`. The main steps are:

### 1. Data exploration

Distribution checks on `Gender`, `Contract`, `State` and `Customer_Status`, including each category's share of customers and share of total revenue.

```sql
SELECT Customer_Status,
       COUNT(Customer_Status) AS TotalCount,
       SUM(Total_Revenue)     AS TotalRev,
       SUM(Total_Revenue) / (SELECT SUM(Total_Revenue) FROM stg_Churn) * 100 AS RevPercentage
FROM stg_Churn
GROUP BY Customer_Status;
```

### 2. Null audit

A `SUM(CASE WHEN ... IS NULL ...)` check across all 32 columns identified missing values in service-related columns, `Value_Deal`, `Churn_Category` and `Churn_Reason`.

| Column(s) | Null Count | Business Meaning | Treatment |
|---|---|---|---|
| `Value_Deal` | 3,548 | Customer has no promotional deal | `'None'` |
| `Multiple_Lines` | 622 | No additional lines | `'No'` |
| `Internet_Type` | 1,390 | No internet service | `'None'` |
| Online Security, Online Backup, Device Protection, Premium Support, Streaming TV / Movies / Music, Unlimited Data | 1,390 each | Customer has no internet service, so add-ons do not apply | `'No'` |
| `Churn_Category`, `Churn_Reason` | 4,686 | Customer did not churn (Stayed or Joined) | `'Others'` |

### 3. Production table

Cleaned data is written into `prod_Churn` using `ISNULL()` replacements, so that downstream reporting has no NULL-driven blanks or distorted aggregations.

```sql
SELECT Customer_ID, Gender, Age, Married, State,
       ISNULL(Value_Deal, 'None')           AS Value_Deal,
       ISNULL(Multiple_Lines, 'No')         AS Multiple_Lines,
       ISNULL(Internet_Type, 'None')        AS Internet_Type,
       ISNULL(Churn_Category, 'Others')     AS Churn_Category,
       ISNULL(Churn_Reason, 'Others')       AS Churn_Reason
       -- remaining columns omitted for brevity
INTO [db_Churn].[dbo].[prod_Churn]
FROM [db_Churn].[dbo].[stg_Churn];
```

### 4. Reporting views for Power BI

```sql
CREATE VIEW vw_ChurnData AS
    SELECT * FROM prod_Churn WHERE Customer_Status IN ('Churned', 'Stayed');

CREATE VIEW vw_JoinData AS
    SELECT * FROM prod_Churn WHERE Customer_Status = 'Joined';
```

Separating joiners from the churn base keeps churn metrics clean and lets the dashboard report new-customer volume independently.

---

## Dashboard

![Churn Analysis Dashboard](Img/Churn_Analysis_page-0001.png)

**Dashboard components**

| Section | Visual | Question Answered |
|---|---|---|
| KPI Cards | Total Customers, New Joiners, Churn Rate, Total Churn | What is the headline health of the customer base? |
| Demographics | Customers and churn rate by age group; churn by gender | Which age groups and genders churn most? |
| Geography | Total churn by state | Where is churn concentrated? |
| Tenure | Customers and churn by tenure group | When in the lifecycle do customers leave? |
| Billing | Churn rate by payment method | Does payment behaviour signal risk? |
| Churn Reasons | Treemap by churn category | Why do customers leave? |
| Services | Service-level churn breakdown; churn rate by internet type | Which products are linked to churn? |
| Interactivity | Slicers for Married status and Monthly Charge Range | Drill into customer segments |

---

## Key Insights

| # | Finding | Evidence |
|---|---|---|
| 1 | **Competitors drive the most churn.** | Competitor-related reasons account for 761 of 1,732 churned customers (44%). The top two reasons are "Competitor had better devices" (289) and "Competitor made better offer" (274). |
| 2 | **Month-to-month contracts are the biggest risk.** | Churn rate is 46.5% on month-to-month vs 11.0% on one-year and 2.7% on two-year contracts. Month-to-month customers make up about 88% of all churn. |
| 3 | **Fiber Optic customers churn the most.** | Fiber Optic churn rate is 41.1%, vs 25.7% (Cable), 19.4% (DSL) and 7.8% (no internet). Fiber Optic accounts for about 66% of all churned customers. |
| 4 | **Payment method is a strong risk signal.** | Mailed Check (37.8%) and Bank Withdrawal (34.4%) churn at more than double the Credit Card rate (14.8%). |
| 5 | **Customers aged 50+ churn more.** | Churn rate for the 50+ group is about 31.6%, vs roughly 23% to 24% for younger groups. |
| 6 | **Support and security add-ons improve retention.** | Customers with Premium Support churn at 15.4% (vs 31.7% without); Online Security customers churn at 14.6% (vs 31.9% without). |
| 7 | **Support experience matters.** | "Attitude" related reasons (support staff and service provider) account for 301 churned customers, the second-largest churn category. |
| 8 | **Tenure alone does not protect against churn.** | The 24+ months group has the highest absolute churn (574 customers), so long-tenure customers still need retention attention. |
| 9 | **Certain promotional deals underperform.** | Customers on Deal 5 churn at 53.8%, against 7.5% for Deal 1. |
| 10 | **Churned customers are high-value.** | Churned customers average a higher monthly charge (about 73.1) than retained customers (about 61.8) and represent about 17.5% of total revenue. |

> Churn rate on the dashboard is calculated as Total Churn / Total Customers (1,732 / 6,418 = 27.0%), with new joiners included in the denominator.

---

## Recommendations

1. **Convert month-to-month customers to annual contracts** using discounts or bundled benefits, since this segment generates about 88% of churn.
2. **Launch a competitive-response program:** device upgrade offers and counter-offers for customers showing at-risk behaviour.
3. **Investigate the Fiber Optic service experience** (pricing, speed, reliability), as it is the single largest churn driver by volume.
4. **Promote Premium Support and Online Security** as bundled add-ons, since adopters show roughly half the churn rate.
5. **Encourage credit-card autopay** for Mailed Check and Bank Withdrawal customers through small incentives.
6. **Invest in support-staff training**, given the volume of churn tied to attitude and service quality.
7. **Review the Deal 5 promotion**, which has the highest churn of all offers.

---

## Author

**Yasir Sheikh**
B.Tech, Computer Science and Engineering, G H Raisoni University, Amravati
Aspiring Data Analyst / BI Analyst, Nagpur, India

[GitHub](https://github.com/mohdyasir5155) | [LinkedIn](https://www.linkedin.com/in/mohd-yasir-sheikh/) | Email: mohdyasir5155@gmail.com

---

*If you found this project useful, consider giving it a star.*

![Churn Analysis Poster ](Img/Churn_Analysis_Poster.png)
