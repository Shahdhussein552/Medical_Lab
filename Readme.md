<div align="center">

<h1>🧪 Medical Laboratory Analytics Dashboard | Power BI</h1>

<h3>Turning Data into Better Healthcare Decisions</h3>

<a href="https://powerbi.microsoft.com/"><img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" /></a>
<a href="https://learn.microsoft.com/en-us/dax/"><img src="https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-0078D4?style=for-the-badge" alt="DAX" /></a>
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status" />

<p align="center">
  <b>An interactive Business Intelligence project exploring a medical laboratory's revenue, operations, turnaround time and patient experience across four branches in Egypt.</b>
</p>

</div>

---

## 📌 Project Overview

The **Medical Laboratory Analytics Dashboard** is an interactive Power BI report built on 3,000 lab orders. It helps decision-makers track revenue and discounts, compare branches and tests, monitor turnaround time (TAT) and delays, and understand patient demographics and satisfaction.

### 📋 Project at a Glance

| Project Detail | Description |
| :--- | :--- |
| **Project Name** | Medical Laboratory Analytics Dashboard |
| **Domain** | Healthcare / Medical Laboratory Analytics |
| **Data Period** | June – November 2026 |
| **Orders** | 3,000 |
| **Branches** | 4 (2 in Ismailia, 1 in Port Said, 1 in Suez) |
| **Tests** | 10 tests in 6 categories |
| **Report Pages** | 5 (Cover + 4 analysis pages) |
| **Main Tool** | Microsoft Power BI Desktop |
| **Data Preparation** | Power Query (header promotion, data typing) |
| **Calculations** | DAX (measures in a dedicated `All Measures` table) |

---

## 📸 Dashboard Preview

### 1. Cover Page
<p align="center"><img src="Capture1.PNG" alt="Cover page" width="90%" /></p>

> *Project title with navigation buttons to the four analysis pages.*

### 2. Executive Overview
<p align="center"><img src="Capture2.PNG" alt="Executive Overview" width="90%" /></p>

> *Headline KPIs, orders by branch, revenue by quarter, visit type split and orders by test category.*

### 3. Financial Analysis
<p align="center"><img src="Capture3.PNG" alt="Financial Analysis" width="90%" /></p>

> *Revenue, discounts and home-visit fees, revenue by test, category and branch, and orders by payment type.*

### 4. Operational Analysis
<p align="center"><img src="Capture4.PNG" alt="Operational Analysis" width="90%" /></p>

> *Turnaround time, delay hours, SLA status, TAT by branch and category, and delayed orders by weekday.*

### 5. Patient Analysis
<p align="center"><img src="Capture5.PNG" alt="Patient Analysis" width="90%" /></p>

> *Unique and repeat patients, satisfaction, gender, age groups and result status.*

---

## 🎯 Business Objectives

- **Revenue:** How much revenue does the lab generate, and how much is given away as discounts?
- **Branches & Tests:** Which branches, categories and tests contribute the most?
- **Operations:** How long do results take, and how often are they delayed?
- **Patients:** Who are the patients, how many return, and how satisfied are they?
- **Service Channel:** How do walk-in visits compare with home sample collection?

---

## 📂 Dataset

Source file: [`Lab data.xlsx`](Lab%20data.xlsx), sheet `medical_lab` (**3,000 rows × 22 columns**).

| Group | Columns |
| :--- | :--- |
| **Order** | `Order_ID`, `Order_Date`, `Order_Time`, `Day_of_Week` |
| **Patient** | `Patient_ID`, `Gender`, `Age`, `Age_Group` |
| **Service** | `Branch`, `Visit_Type`, `Test_Category`, `Test_Name` |
| **Financial** | `Base_Price_EGP`, `Payment_Type`, `Discount_Pct`, `Home_Visit_Fee_EGP`, `Net_Revenue_EGP` |
| **Operations & Quality** | `Expected_TAT_Hours`, `Actual_TAT_Hours`, `SLA_Status`, `Result_Status`, `Patient_Satisfaction` |

---

## 🧹 Data Preparation

1. **Import:** Loaded the `medical_lab` sheet with Power Query.
2. **Typing:** Promoted headers and set text, date, time and numeric data types.
3. **Calculated column:** Added `SLA_Status_Clean`, which marks an order **On-Time** only if actual TAT is less than or equal to expected TAT.
4. **Measures table:** Kept all DAX measures in `All Measures`.

---

## 🗂️ Dashboard Pages

| # | Page | Slicers |
| :-: | :--- | :--- |
| 1 | **Cover** | Navigation only |
| 2 | **Executive Overview** | Date, Branch, Gender, Visit Type |
| 3 | **Financial Analysis** | Date, Branch, Payment Type, Test Category |
| 4 | **Operational Analysis** | Date, Branch, Visit Type, Test Category |
| 5 | **Patient Analysis** | Branch, Gender, Age Group, Visit Type |

---

## ✨ Key Features

- 🧭 Page navigation buttons, arrows and a home button.
- 🎛️ Filter icon and bookmarks for the slicer views.
- 📊 KPI cards, bar, column, line and donut charts.
- 🧮 Explicit DAX measures in a dedicated table.

---

## 📈 Key Performance Indicators

| KPI | Value |
| :--- | ---: |
| Total Revenue | EGP 757.13K |
| Total Orders | 3,000 |
| Average Revenue per Order | EGP 252.38 |
| Total Discounts | EGP 117.16K |
| Home Visit Fees | EGP 23.7K |
| Unique Patients | 1,480 |
| Repeat Patients | 898 |
| Average Satisfaction | 4.11 / 5 |
| Average TAT | 7.68 hours |
| Average Delay (delayed orders only) | 1.30 hours |
| On-Time Orders | 1,187 |
| Delayed Orders | 1,813 |
| On-Time Rate | 39.57% |

---

## 💡 Key Insights

### 💰 Financial
- **Ismailia - El Sheikh Zayed** leads with about **EGP 308K (40.7%)** of revenue and 1,197 orders.
- **Biochemistry** is the largest category at about **EGP 363K (47.9%)**.
- **Vitamin D** is the top test by revenue (**EGP 122K**) with only 214 orders, while **CBC** has the most orders (699) and earns **EGP 114K**.
- **Cash** is the most common payment type (**45.1%** of orders).
- Monthly revenue ranged from about **EGP 116K to 132K**. The quarterly chart's first and last quarters are partial (1 and 2 months of data), so they should not be compared directly with Q3.

### ⏱️ Operations
- **60.4%** of orders exceeded their expected TAT.
- **Home sample collection** is delayed far more often (**85%**) than walk-in (**56%**).
- **Vitamins** have the longest average TAT (about **24 hours**), and **Clinical Pathology** has the highest delay rate (**71%**).
- **Sunday** has the most delayed orders (310), but it is also the busiest day.

### 🧑‍⚕️ Patients
- **898 of 1,480** patients (**60.7%**) placed more than one order.
- **Female** patients make up **54%**, and ages **35–54** account for the most orders (1,435).
- Satisfaction is lower for **home collection (3.5)** than for **walk-in (4.2)**, and almost identical across branches (about 4.1).
- **4.2%** of results are **Critical** and **29.4%** are **Abnormal**.

---

## 🚀 Recommendations

- Review home-collection logistics, where both delays and satisfaction are weakest.
- Investigate delays in short-TAT tests such as Urine Analysis and CBC.
- Agree on one official SLA rule and apply it across all reporting.

---

## 🧮 DAX Measures

```DAX
Total Orders = DISTINCTCOUNT ( 'medical_lab'[Order_ID] )

Total Revenue = SUM ( 'medical_lab'[Net_Revenue_EGP] )

Average Revenue per Order = DIVIDE ( [Total Revenue], [Total Orders] )

Total Discounts =
SUMX ( 'medical_lab', 'medical_lab'[Base_Price_EGP] * 'medical_lab'[Discount_Pct] / 100 )

Unique Patients = DISTINCTCOUNT ( medical_lab[Patient_ID] )

Repeated Patients =
COUNTROWS (
    FILTER (
        VALUES ( 'medical_lab'[Patient_ID] ),
        CALCULATE ( DISTINCTCOUNT ( 'medical_lab'[Order_ID] ) ) > 1
    )
)

Average Satisfaction = AVERAGE ( 'medical_lab'[Patient_Satisfaction] )

Average TAT = AVERAGE ( 'medical_lab'[Actual_TAT_Hours] )

Delayed Orders =
CALCULATE ( [Total Orders], 'medical_lab'[SLA_Status_Clean] = "Delayed" )

On-Time Orders =
CALCULATE ( [Total Orders], 'medical_lab'[SLA_Status_Clean] = "On-Time" )

On-Time Rate = DIVIDE ( [Total Orders] - [Delayed Orders], [Total Orders], 0 )

Average Delay Hours =
AVERAGEX (
    FILTER ( 'medical_lab', 'medical_lab'[Actual_TAT_Hours] > 'medical_lab'[Expected_TAT_Hours] ),
    'medical_lab'[Actual_TAT_Hours] - 'medical_lab'[Expected_TAT_Hours]
)
```

---

## 🗃️ Repository Structure

```
📦 Medical-Lab-Analytics-Dashboard
 ┣ 📄 Readme.md
 ┣ 📊 final project.pbix
 ┣ 📥 Lab data.xlsx
 ┣ 🖼️ Capture1.PNG  (Cover)
 ┣ 🖼️ Capture2.PNG  (Executive Overview)
 ┣ 🖼️ Capture3.PNG  (Financial Analysis)
 ┣ 🖼️ Capture4.PNG  (Operational Analysis)
 ┗ 🖼️ Capture5.PNG  (Patient Analysis)
```

---

## ⬇️ Download

- 📊 [final project.pbix](final%20project.pbix): open with **Power BI Desktop**.
- 📥 [Lab data.xlsx](Lab%20data.xlsx): the source dataset.

---

## ⚠️ Limitations & Considerations

- This is a **descriptive analysis** with no forecasting or statistical testing.
- The data covers **six months**, so yearly seasonality cannot be assessed.
- There is **no cost data**, so profit and margin cannot be calculated.
- The model uses **one flat table** rather than a star schema.
- The source `SLA_Status` column shows **1,040** delayed orders, while the report's `SLA_Status_Clean` shows **1,813**. The source column appears to allow a tolerance of about 15% above expected TAT; the report allows none.

---

## 👤 About the Author

<div align="center">

<b>Shahd Hussein</b>
<br />
<i>Data Analyst | Power BI</i>
<br /><br />
<a href="https://www.linkedin.com/in/shahd-hussein-75550b290/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

</div>

---

## 💬 Feedback

Feedback and suggestions are welcome. If you found this project useful, ⭐ star the repository.
