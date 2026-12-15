<div align="center">

# 💳 Banking Transaction Analysis — Executive & Transaction Intelligence Dashboard

### Power BI Dashboard | Banking & Transaction Analytics

**Transaction Performance · Customer Segments · Geographic Insights · Audit & Risk Monitoring**

📅 **Active View:** Year 2025 (Dynamic Metric: Total Amount)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/en-in/microsoft-365/excel)
[![Banking Analytics](https://img.shields.io/badge/Banking-Transaction%20Analytics-003B71?style=for-the-badge)]()

</div>

---

## 📊 Project Overview

This project presents an interactive **Banking Transaction Analysis Dashboard** built in **Microsoft Power BI** to track transaction volume and value, fee and tax generation, customer segment activity, transaction status reliability, state-level distribution, and granular transaction records.

The report is structured across two complementary views—**Overview Analysis** and **Transactions**—with dynamic metric switching and interactive slicers so stakeholders can move from high-level performance trends to row-level transaction inspection.

### 🎯 Business Objectives

- Monitor total transaction value, transaction counts, average transaction size, fees, and tax across reporting periods.
- Track monthly transaction trends and transaction completion vs. failure/pending rates.
- Evaluate transaction value across customer segments and gender demographics.
- Compare state-level transaction distribution and transaction-type fee/tax contributions.
- Support granular transaction-level auditing and operational review in the Transactions view.

---

## 🖼️ Dashboard Preview

### Overview Analysis Dashboard

<img src="Screenshots/Overview%20Analysis.png" alt="Banking Transaction Analysis - Overview Analysis" width="100%">

<br>
*High-level view of transaction KPIs, monthly volume/value trends, status breakdown, customer segments, state rankings, transaction types, and gender split.*

### Transactions Detail Dashboard

<img src="Screenshots/Transactions.png" alt="Banking Transaction Analysis - Transactions View" width="100%">

<br>
*Granular transaction table displaying Transaction ID, Customer Name, Transaction Date, Transaction Type, Transaction Status, Gender, Customer Segment, State, Total Amount, Total Fees, and Total Tax.*

---

## 📈 Key Performance Indicators

The dashboard highlights the following key metrics (shown for **2025** with **Total Amount** selected):

| KPI | Dashboard Value | YoY Comparison |
|---|---:|---|
| Total Amount | ₹ 137.53M | 1.41% Vs Previous Year |
| Total Transactions | 14.94K | -0.57% Vs Previous Year |
| Avg Transaction Value | ₹ 9.20K | 1.98% Vs Previous Year |
| Total Fees | ₹ 216.94K | -0.17% Vs Previous Year |
| Total Tax | ₹ 39.04K | -0.26% Vs Previous Year |

*Values are displayed as presented in the portfolio dashboard screenshots.*

---

## 📊 Dashboard Features & Analysis

### 1️⃣ Overview Analysis

Provides a consolidated snapshot of banking transaction performance and customer behavior.

**Key visualizations & breakdowns:**
- **Monthly Trend (`Total Amount by Month`):** Area/line trend from Jan to Dec (peaking around July and dipping in September in the 2025 view).
- **Transaction Status (`Total Amount by Transaction Status`):** Donut breakdown across **Success** (₹ 117.4M / 85.4%), **Failed** (₹ 14.4M / 10.4%), and **Pending** (₹ 5.8M / 4.2%).
- **Customer Segment (`Total Amount by Customer Segment`):** Horizontal bar comparison across **Retail** (₹ 76M), **Premium** (₹ 26M), **SME** (₹ 21M), **Corporate** (₹ 9M), and **Wealth** (₹ 6M).
- **Geographic Distribution (`Total Amount by State`):** Ranked state breakdown led by **Maharashtra** (₹ 22M), **Karnataka** (₹ 16M), **Gujarat** (₹ 15M), **Tamil Nadu** (₹ 14M), **Uttar Pradesh** (₹ 13M), **Madhya Pradesh** (₹ 12M), **Haryana** (₹ 8M), and **Kerala** (₹ 7M).
- **Transaction Type Matrix (`Transaction Type Analysis`):** Multi-column matrix comparing **Amount**, **Fees**, **Tax**, and **Transactions** across **Loan EMI**, **Transfer**, **Deposit**, **Investment**, **Card Payment**, **Withdrawal**, **Bill Payment**, **Interest Credit**, **Refund**, and **Fee Charge**.
- **Demographic Split (`Total Amount by gender`):** Donut breakdown comparing **Female** (₹ 72.6M / 52.8%) and **Male** (₹ 65.0M / 47.2%).

### 2️⃣ Transactions View

Provides a detailed, filterable transaction ledger for operational drill-down and exception review.

**Key details:**
- Displays persistent top KPI cards alongside a multi-column transaction table.
- Columns include **Transaction ID**, **Customer_Name**, **Transaction Date**, **Transaction Type**, **Transaction Status**, **Gender**, **Customer Segment**, **State**, **Total Amount**, **Total Fees**, and **Total Tax**.
- Supports filtering via left-panel slicers (**Year**, **Dynamic Matrics**, **Occupation**, **Category**) and page navigation buttons (**Overview Analysis**, **Transactions**).

---

## 💡 Key Business Insights

Based on the displayed dashboard views:

| Business Area | Key Insight |
|---|---|
| Transaction Value | Total amount reached **₹ 137.53M** across **14.94K** transactions in the displayed 2025 view, with an average transaction value of **₹ 9.20K**. |
| Success vs. Exceptions | **85.4%** (₹ 117.4M) of total amount is marked **Success**, while **10.4%** (₹ 14.4M) is **Failed** and **4.2%** (₹ 5.8M) is **Pending**. |
| Top Customer Segment | **Retail** accounts for the largest share of transaction value (**₹ 76M**), ahead of **Premium** (**₹ 26M**) and **SME** (**₹ 21M**). |
| Leading Transaction Types | **Loan EMI** (**₹ 40.0M**, 2.8K transactions), **Transfer** (**₹ 36.2M**, 2.5K transactions), and **Deposit** (**₹ 20.3M**, 1.5K transactions) lead transaction value in the matrix. |
| Geographic Concentration | **Maharashtra** (**₹ 22M**), **Karnataka** (**₹ 16M**), and **Gujarat** (**₹ 15M**) lead the displayed state rankings. |
| Gender Distribution | Transaction amount is fairly balanced with a slight edge toward **Female** (**52.8%**, ₹ 72.6M) versus **Male** (**47.2%**, ₹ 65.0M). |

---

## 📉 Visualizations Used

The dashboard combines multiple Power BI components to support both executive monitoring and detail exploration:

- **KPI Cards** — Total Amount, Total Transactions, Avg Transaction Value, Total Fees, and Total Tax with YoY percentage indicators.
- **Line / Area Chart** — Monthly transaction trend (`Total Amount by Month`).
- **Donut Charts** — Transaction status share and gender split.
- **Bar Charts** — Customer segment and state-wise comparisons.
- **Matrix & Table Visuals** — Aggregated metrics by transaction type and row-level transaction records.
- **Page Navigation & Slicers** — View switching (`Overview Analysis` / `Transactions`) and filtering by `Year`, `Dynamic Matrics`, `Occupation`, and `Category`.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard layout, page navigation, and visuals |
| Power Query | Data cleaning, shaping, and transformation |
| DAX | KPI measures, YoY comparisons, and dynamic metric logic |
| Microsoft Excel | Source dataset preparation and validation |

---

## 📂 Repository Structure

```text
Banking-Transaction-Analysis/
│
├── README.md
│
├── Screenshots/
│   ├── Overview Analysis.png
│   └── Transactions.png
│
├── dataset/
│   └── Banking_Transactions_Dataset.xlsx
│
└── dashboard/
    └── Banking_Transaction_Analysis.pbix
```

*Repository structure is a suggested organization. Include only files that are actually available in your project.*

---

## 🚀 How to Explore the Project

1. Download or clone this repository.
2. Open the dataset in Microsoft Excel to explore the source data.
3. Open the `.pbix` file using Power BI Desktop.
4. Explore the interactive dashboard.
5. Use the Financial Year and State filters to analyze different business periods and regions.

---

## 🎓 Skills Demonstrated

- Financial Data Analysis
- Banking KPI Analysis
- Business Intelligence
- Data Cleaning & Transformation
- Power Query
- DAX Measures
- Data Modeling
- Interactive Dashboard Development
- Customer Segmentation
- Financial Performance Reporting
- Business Insight Generation

---

## 👨‍💻 Author

**S. Sathiyamoorthi**

Aspiring Data Analyst | Power BI Developer

📊 Specialization: Financial Analytics | Business Intelligence | Data Visualization

🔗 LinkedIn: [www.linkedin.com/in/sathiyamoorthi-s-mis]

---

⭐ **If you find this project useful, consider giving this repository a star!**

*This project is developed as a portfolio demonstration of banking analytics and business intelligence using Microsoft Power BI. Unless independently verified, the dashboard figures should be treated as illustrative portfolio data rather than official Bank of Baroda financial disclosures.*
