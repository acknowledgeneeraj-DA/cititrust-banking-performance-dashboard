# 🏦 CitiTrust - Financial & Banking Performance Analytics Dashboard

## 📌 Executive Summary
The **CitiTrust Financial Analytics Dashboard** is an end-to-end Power BI reporting solution designed for banking leadership and financial analysts. It provides critical insights into key financial metrics, customer transaction behaviors, portfolio performance, and risk distribution to enable data-driven strategic decisions.

---

## 🖼️ Dashboard Preview

### 1. Executive Banking Overview
![Executive Banking Dashboard](Images/Executive%20Banking%20Dashboard.png)

### 2. Loan & Risk Analysis
![Loan and Risk Dashboard](Images/Loan%20and%20Risk%20Dashboard.png)

### 3. Branch P&L Performance
![Branch P and L](Images/Branch%20P%20and%20L.png)

---

## 🎯 Business Objectives & Key Questions Answered
* **Revenue & Growth:** Track overall revenue, interest margins, and month-over-month growth across branches.
* **Risk & Portfolio Health:** Identify non-performing assets, high-risk loan categories, and default rates.
* **Customer Segmentation:** Analyze wealth tiers, card usages, deposit activity levels, and customer retention metrics.
* **Branch Performance:** Monitor branch P&L, benchmarks, and operational efficiencies.

---

## 🛠️ Tech Stack & Methods Used
* **Power BI Desktop:** Report UI/UX Design, Interactive Visuals, Drill-through pages.
* **Power Query (ETL):** Data cleansing, type transformations, custom dynamic columns, and error handling.
* **DAX (Data Analysis Expressions):** Time Intelligence calculations (YTD, YoY Growth, Rolling Averages), dynamic KPI status indicators.
* **Data Source:** Raw CSV data (`/Dataset` directory).

---

## 📐 Data Architecture
* **Schema:** Star Schema architecture connecting Fact tables (Transactions/Loans/P&L) with Dimension tables (Customer, Date, Branch, Cards).
* **Relationships:** Clean 1-to-many (1:*) relationships with unidirectional cross-filtering.

---

## 📊 Key Insights & Business Impact
1. **Portfolio Distribution:** Primary revenue driver identified in retail banking, contributing significantly to overall profit margins.
2. **Risk Indicator:** High-risk loan exposure concentrated in specific demographics, signaling a need for policy adjustment.
3. **Branch Profitability:** Key benchmarks highlighted top-performing vs underperforming branch locations.

---

## 🚀 How to Explore This Project
1. Clone or download this repository.
2. Open `cititrust powerbi dashboard.pbix` in **Power BI Desktop**.
3. (Optional) Re-point the data source to the `/Dataset` folder if prompts appear upon refresh.

---
**Author:** Neeraj  
**GitHub Profile:** [@acknowledgedneeraj-DA](https://github.com/acknowledgedneeraj-DA)
