# Spend Analysis & Strategic Procurement Dashboard (Excel)

##  Overview
This project delivers an interactive Spend Analysis Dashboard created in Microsoft Excel based on transaction-level procurement data (~1.24M € total spend). The objective is to identify spend concentrations, automate ABC classification, and derive actionable insights for strategic purchasing and supplier risk management.

![Dashboard Preview](dashboard_preview2.png)

---

##  Data Source
[Company Purchasing Dataset](https://www.kaggle.com/datasets/shahriarkabir/company-purchasing-dataset) by Shahriar Kabir on Kaggle (CC0: Public Domain). It contains 500 synthetic procurement transactions from 2024 and no real company data. The source lists prices in USD. For this project, the amounts are treated as euros (1:1, no currency conversion).

---

##  Key Features
* **Dynamic Pivot Analysis:** Aggregated total spend across product categories, suppliers, and individual buyers.
* **Automated ABC Classification:** Implemented nested logic formulas (`IF`) based on cumulative spend percentage thresholds (A: ≤ 70%, B: ≤ 98%, C: > 98%).
* **Bar Chart Visualization:** Visualized spend by category to highlight high-priority categories.
* **Interactive Slicer:** Embedded a `Buyer` slicer to dynamically filter all dashboard components in real time.

---

##  Key Findings & Strategic Insights

| Category | Spend (€) | Share (%) | ABC Class | Strategic Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **Electronics** | 697.805,23 € | 56,25 % | **A** | High-value priority: Dual-sourcing assessment to mitigate high supplier concentration risks. |
| **Software** | 336.018,00 € | 27,09 % | **B** | Strategic sourcing: Conduct contract & license model reviews for cost reduction. |
| **Furniture** | 172.818,61 € | 13,93 % | **B** | Strategic sourcing: Evaluate supplier performance and negotiate volume terms. |
| **Accessories** | 20.857,24 € | 1,68 % | **C** | Process optimization: Implement standard catalog purchasing to reduce manual efforts. |
| **Stationery** | 6.753,18 € | 0,54 % | **C** | Process optimization: Consolidate small orders via framework agreements. |
| **Office Supplies** | 6.328,27 € | 0,51 % | **C** | Automated ordering / E-procurement to minimize administrative costs. |


---

##  Tech Stack & Tools Used
* **Tool:** Microsoft Excel (PivotTables, Advanced Formulas, Slicers, Bar Chart)
* **Methodologies:** Spend Analysis, ABC Categorization, Pareto Principle (80/20 Rule), Strategic Sourcing Frameworks

---

##  How to Use
1. Clone or download this repository.
2. Open `Spend_Analysis_Dashboard.xlsx`.
3. Use the **Buyer Slicer** on the right side of the sheet to filter spend dynamically across team members.
