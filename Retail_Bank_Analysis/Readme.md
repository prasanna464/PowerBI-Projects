# Retail Bank Transaction Analysis Dashboard

An interactive **Power BI** project that explores retail banking performance across customers, accounts, transactions, loans, and card products. The report is designed to help a retail banking team understand customer profiles, account activity, transaction behaviour, loan performance, and product engagement through KPIs and interactive visualisations.

> **Project role:** BI Analyst  
> **Primary tool:** Microsoft Power BI  
> **Technologies:** Power BI, DAX, Power Query, Microsoft Excel

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dataset Overview](#dataset-overview)
- [Project Workflow](#project-workflow)
- [Dashboard Pages](#dashboard-pages)
  - [1. Executive Overview](#1-executive-overview)
  - [2. Customer Analysis](#2-customer-analysis)
  - [3. Account Analysis](#3-account-analysis)
  - [4. Transaction Analysis](#4-transaction-analysis)
  - [5. Loan Analysis](#5-loan-analysis)
  - [6. Card Usage Analysis](#6-card-usage-analysis)
- [Key Dashboard Highlights](#key-dashboard-highlights)
- [Tools and Skills Demonstrated](#tools-and-skills-demonstrated)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)

---

## Project Overview

Retail banks manage a wide range of products and services, including customer accounts, debit and credit cards, loans, and everyday financial transactions. Analysing these areas independently can make it difficult for management to understand the overall customer relationship and banking performance.

The objective of this project was to transform raw banking data into an interactive business intelligence report. The work covered data loading, data quality checks, data cleaning, data modelling, KPI identification, DAX calculations, and dashboard development.

The final Power BI report contains **six pages**: one executive summary and five analytical pages covering the main business objectives.

## Business Objectives

The analysis was organised around five business questions:

1. **Customer Profile and Segmentation** – Who are the bank's customers, and how do demographics, income, credit scores, location, activity, and KYC status differ across customer segments?
2. **Account Usage and Branch Activity** – How are accounts distributed across account types and branches, and how do balances and account statuses compare?
3. **Transaction Patterns** – How do transaction values, types, channels, and statuses vary over time?
4. **Loan Performance and Repayment Behaviour** – What is the loan portfolio composition, how much balance remains outstanding, and how are loans distributed by repayment status?
5. **Card Usage and Product Engagement** – How are debit and credit cards distributed across networks, what are the credit and outstanding balances, and how actively are customers using banking products?

An executive summary brings together headline indicators from these areas for a high-level view.

## Dataset Overview

The project documentation describes seven banking data tables and one date table.

| Table | Raw rows | Columns |
|---|---:|---:|
| customers | 500 | 13 |
| accounts | 700 | 10 |
| branches | 40 | 7 |
| cards | 600 | 10 |
| loans | 300 | 13 |
| loan_payments | 2,000 | 11 |
| transactions | 5,000 | 10 |
| date_table | 6,940 | Date range: 2010-01-01 to 2028-12-31 |

*These are the raw dataset sizes stated in the project documentation, before the cleaning and modelling workflow.*

### Data Preparation

Power Query was used to inspect and prepare the source tables before analysis. The documented data-quality checks included:

- Reviewing column distribution and column profiles for categorical fields.
- Trimming leading and trailing spaces.
- Cleaning text values and standardising category casing.
- Checking missing customer segment values and retaining them with an explicit `Unspecified` category where appropriate.
- Assigning suitable data types: text for IDs, date for date fields, decimal for monetary/rate fields, and whole number for count-style fields.
- Keeping the transformation steps visible in Power Query's **Applied Steps** pane for traceability.

The project documentation notes that core outcome fields such as account status, loan status, transaction status, loan-payment status, and activity flags were already clean. The cleaning focus was therefore on descriptive and categorical fields.

### Data Model

The data model was designed in Power BI Model view by identifying relationships among customers, accounts, branches, cards, loans, loan payments, transactions, and the date table.

Relationship cardinality, filter direction, and date relationships were considered as part of model validation. The model was checked using visuals to identify unexpected duplication, inflated totals, or missing values.

## Project Workflow

1. **Business understanding** – Reviewed the retail banking context, stakeholder needs, and analysis objectives.
2. **Data loading** – Imported the seven banking tables and the date table into Power BI.
3. **Data cleaning** – Profiled categorical columns, handled text inconsistencies and missing segment values, and verified data types in Power Query.
4. **Data modelling** – Built and validated table relationships in Model view.
5. **KPI identification** – Selected indicators for customer and account growth, value, loan performance, and product engagement.
6. **DAX development** – Created measures and calculated columns to support the required business analysis and dashboard visuals.
7. **Dashboard development** – Built five objective-focused report pages and one executive summary page.
8. **Business interpretation** – Used KPI cards, charts, tables, and slicers to make the information easier to explore.

---

## Dashboard Pages

### 1. Executive Overview

The executive page gives a consolidated view of the bank's customer base, account balances, loan delinquency, card activity, cross-sell performance, transaction value, customer segments, and product engagement.

**KPIs shown in the screenshot:**

- Total Customers: **500**
- Active Customers: **84.8%**
- Active Account Balance: **$2.53M**
- Loan Delinquency Rate: **65.1%**
- Active Cards: **9.7%**
- Cross-Sell Rate: **52.2%**
- Total Transaction Value: **8.4M** (for the selected year shown)

**Visuals include:**

- Customer acquisition trend by month.
- Customer segment distribution.
- Transaction value trend by quarter.
- Customer product engagement by number of products.
- Loan status distribution.
- Year slicer.

![Executive Overview](assets/Executive_Overview.png)

### 2. Customer Analysis

This page focuses on customer demographics, financial profile, segmentation, and KYC status.

**KPIs shown in the screenshot:**

- Average Annual Income: **$151.7K**
- Average Credit Score: **683**
- Median Annual Income: **$139.0K**
- High Credit Score: **33.8%**
- Multi-Product Customers: **316**

**Visuals include:**

- Customer gender distribution.
- Credit score analysis across segment, gender, KYC status, and age group.
- KYC status distribution.
- Customer distribution by state.
- Customer income distribution.
- Customer age distribution.
- Segment and city slicers.

![Customer Analysis](assets/Customer_Page.png)

### 3. Account Analysis

This page analyses the account portfolio, account status, account opening patterns, account types, balances, and branch-level account value.

**KPIs shown in the screenshot:**

- Total Accounts: **700**
- Active Accounts: **497**
- Active Account Balance: **$10.20M**
- Average Account Balance: **14.57K**
- Closed Account: **29.0%**

**Visuals include:**

- Account opening trend.
- Account status distribution.
- Account type status mix.
- Account balance by account type.
- Top 10 branches by account balance.
- Account type and status slicers.

![Account Analysis](assets/Accounts_Page.png)

### 4. Transaction Analysis

This page explores transaction volume, transaction value, success and failure status, transaction types, and channel performance.

**KPIs shown in the screenshot:**

- Total Transactions: **5K**
- Total Transaction Value: **35.9M**
- Average Transaction Value: **7.18K**
- Successful Transactions: **33.76%**
- Failed Transactions: **2K**

**Visuals include:**

- Transaction trend by year.
- Transaction type ranking by year.
- Transaction success-rate gauge.
- Transaction status distribution.
- Transaction value breakdown by channel, transaction type, and status.
- Transaction channel performance table.
- Channel, transaction year, and transaction type slicers.

![Transaction Analysis](assets/Transactions_Page.webp)

### 5. Loan Analysis

This page evaluates the loan portfolio, disbursement trend, loan types, outstanding balances, and loan status distribution.

**KPIs shown in the screenshot:**

- Total Loans: **300**
- Active Loans: **65**
- Delinquent Loans: **169**
- Loan Delinquency Rate: **56.3%**
- Outstanding Loan Balance: **$53.44M**

**Visuals include:**

- Loan disbursement trend by year.
- Loans by type.
- Loan status by loan type matrix.
- Loan status distribution.
- Outstanding balance by loan type.
- Loan risk analysis using interest rate and outstanding balance.
- Loan type, purpose, and loan status slicers.

![Loan Analysis](assets/Loans_Page.png)

### 6. Card Usage Analysis

This page explores debit and credit card distribution, active card metrics, credit limits, outstanding balances, card networks, reward points, and expiry trends.

**KPIs shown in the screenshot:**

- Total Cards: **600**
- Active Cards: **37**
- Active Cards: **6.2%**
- Total Credit Limit: **5.88M**
- Total Outstanding Balance: **2.46M**
- Average Credit Limit: **9.80K**
- Credit Utilization: **41.79%**

**Visuals include:**

- Card issuance trend.
- Card count by type.
- Cards expiring by year.
- Card distribution by network.
- Average reward points by network.
- Card count by network and type.
- Card type and network slicers.

![Card Usage Analysis](assets/Card_Usage.png)

---

## Key Dashboard Highlights

The following values are visible in the supplied dashboard screenshots and are presented as dashboard outputs, not as independently audited business results:

- The customer page reports **500 customers** and **316 multi-product customers**.
- The accounts page reports **700 accounts**, of which **497 are active**.
- The transaction page reports **5,000 transactions** and a total transaction value of **35.9M**.
- The loans page reports **300 loans** and an outstanding loan balance of **$53.44M**.
- The card page reports **600 cards**, with a displayed credit utilisation of **41.79%**.
- The executive page brings selected customer, account, loan, card, and transaction indicators together.

These indicators can be explored further using the slicers and filters on the relevant report pages.

**Validation note:** Some headline metrics differ between the executive and detailed pages in the supplied screenshots (for example, loan delinquency is shown as 65.1% on the executive page and 56.3% on the loans page; active-card percentage is shown as 9.7% and 6.2%, respectively). Review the related DAX measures, filter context, and definitions before presenting these as directly comparable figures.

## Tools and Skills Demonstrated

| Area | Tools / Concepts |
|---|---|
| Business Intelligence | Power BI |
| Data Transformation | Power Query |
| Calculations | DAX measures and calculated columns |
| Data Analysis | KPI analysis, trend analysis, segmentation |
| Data Modelling | Relationships, cardinality, filter direction, date table |
| Visualisation | KPI cards, line charts, bar charts, donut charts, treemaps, matrices, tables, gauges, slicers |
| Data Preparation | Data profiling, trimming, text cleaning, missing-value handling, data-type validation |

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` report file using **Power BI Desktop**.
3. If the source data files are included separately, update the data-source paths as required.
4. Refresh the data if the source files are available.
5. Navigate through the six report tabs and use the slicers to explore the data.

> **Note:** This repository README includes the dashboard screenshots. Add your Power BI `.pbix` file and source dataset files to the repository separately if you intend to share the fully interactive report. The screenshots alone are static previews.

## Repository Structure

```text
Retail-Bank-Transaction-Analysis/
│
├── README.md
│
├── assets/
│   ├── Executive_Overview.png
│   ├── Customer_Page.png
│   ├── Accounts_Page.png
│   ├── Transactions_Page.webp
│   ├── Loans_Page.png
│   └── Card_Usage.png
│
├── Retail_Bank_Transaction_Analysis.pbix   # Add your Power BI file
└── data/                                   # Add source data files if shareable
```

---

**Project:** Retail Bank Transaction Analysis  
**Dashboard Tool:** Microsoft Power BI  
**Focus:** Customer Intelligence, Account Analysis, Transaction Analytics, Loan Performance, and Card Usage
