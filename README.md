# PowerBI-Assignment-26th-Dec-2026# 📊 Orders & Sales Target Data Transformation (Power BI)

## 📌 Project Overview
This repository documents an end-to-end **ETL (Extract, Transform, Load)** and data modeling workflow in **Microsoft Power BI** using **Power Query Editor** and **Model View**. Starting from three raw CSV files (`List of Orders.csv`, `Order Details.csv`, and `Sales target.csv`), the dataset was cleaned, enriched with custom and conditional columns, deduplicated, aggregated, and connected into a relational data model ready for reporting.
## 🎯 Step-by-Step Workflow & Implementation
### 1. Data Ingestion
* **Initial Load:** Imported `List of Orders.csv` directly into Power BI via the start screen upload option.
* **Power Query Setup:** Opened `List of Orders` in Power Query Editor using **Transform Data**, then imported `Order Details.csv` and `Sales target.csv`.
### 2. Data Cleaning & Type Standardization
* **Row Restriction:** Restricted the `List of Orders` table to the first 500 records using **Remove Rows > Keep Top Rows (500)**.
* **Data Types:**
  * Set `Order Date` in `List of Orders` to **Date**.
  * Changed `Amount` and `Target` columns to **Fixed Decimal Number** for accurate currency handling.
* **Text Formatting:** Converted the `CustomerName` column to **Proper Case** to ensure consistent capitalization.
* **Column Merging:** Merged the `City` and `State` columns using a **comma separator** to create a unified **`Location`** column in the format `'City, State'`.
### 3. Feature Engineering & Conditional Logic
* **`Profit Margin` (Custom Column):** Created a calculated column measuring profitability as a percentage:
  `Profit / Amount`
* **`Profit Status` (Conditional Column):** Used Power Query's **Conditional Column** builder on the `Profit` column:
  * `< 0` → `"Loss"`
  * `= 0` → `"Break-Even"`
  * `> 0` → `"Profit"`
### 4. Merging & Data Quality Checks
* **Table Merge (`Orders Data`):** Merged `List of Orders` and `Order Details` into a single combined table named **`Orders Data`** using the **`Order ID`** key.
* **Missing Values:** Audited the dataset for null/blank entries; **no missing values were identified**.
* **Duplicate Handling:** Checked for duplicates across the **entire table** rather than individual columns—preventing accidental deletion of valid line items where the same customer purchased multiple products across different categories.
### 5. Sorting & Filtering for Analysis
Within the **`Orders Data`** table:
* **Trend Analysis:** Sorted orders by **`Order Date`** in **descending** order to surface the most recent transactions.
* **Regional Focus:** Filtered orders to focus on a specific state (e.g., **Tamil Nadu**) for localized analysis.
### 6. Aggregations & Summary Tables
* **`Order Details` Summary:** Duplicated the `Order Details` table and aggregated metrics to calculate **Order ID count**, **average profit by Category**, and **total amount by Sub-Category**.
* **`Sales Target` Monthly Aggregation:**
  1. In **Transform Data**, duplicated the `Sales Target` table.
  2. Transformed `Order Date` into **Name of Month** (since the dataset only covers a single year—**2026**; for multi-year datasets, **Start of Month** would be used to keep years separate).
  3. Applied **Group By** on `OrderDate` → New Column Name: **`Total Target Amount`** → Operation: **Sum** → Column: **`Target Amount`**.
### 7. Data Modeling & Relationships
* **`List of Orders` ↔ `Order Details`:** Established a relationship in **Model View** using the **`Order ID`** column.
* **`Order Details` ↔ `Sales Target`:** Built and verified an **active relationship** based on the **`Category`** column via **Manage Relationships** in the connection/model view.
## 🛠️ Tools & Features Used
* **Microsoft Power BI Desktop**
* **Power Query Editor:** Keep Top Rows, Data Type Formatting, Proper Case, Merge Columns, Custom & Conditional Columns, Merge Queries, Remove Duplicates, Group By, Date Transformation
* **Model View:** Relationship Management & Schema Design
## 📂 Repository Contents
* `List of Orders.csv`, `Order Details.csv`, `Sales target.csv` — Raw source datasets.
* `*.pbix` — Completed Power BI project file containing all queries, transformations, and relationships.
* `README.md` — Project documentation detailing transformation steps and modeling decisions.
## 🚀 How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Open **Transform Data** to inspect the applied steps in Power Query Editor, and switch to **Model View** to explore the active relationships.
```[cite: 4, 5]
