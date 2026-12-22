# Olist E-Commerce — Sales & Delivery Performance Dashboard (Excel)

## 📌 Project Overview
This project presents an end-to-end **Business Intelligence & Data Analysis solution built entirely in Microsoft Excel** using the Brazilian **Olist E-Commerce public dataset** (~100,000 orders from 2016 to 2018). 

Acting as a Data Analyst, the objective was to audit, clean, model, and visualize multi-table transactional data to monitor **commercial growth** and **logistics performance** across Brazil.

---

## 🎯 Interactive Dashboard Demo
The dashboard features dynamic KPI cards and cross-connected slicers (**Year** and **Customer State**) allowing users to filter all charts simultaneously.

https://github.com/Z-skr/Olist-Ecommerce-Excel-Dashboard/blob/main/demo.gif
![Page 1 - Sales Performance](demo.gif)
---

## 📊 Dashboard Pages

### Page 1 — Sales Performance
Focuses on revenue generation, seasonality, product categories, geographic distribution, and payment methods:
* **Key Metrics:** Total Product Sales (`R$ 13.59M`), Total Orders (`99,441`), and Total Freight Value (`R$ 2.25M`).
* **Visualizations:** Monthly Product Sales Trend, Top 10 Product Categories by Sales, Product Sales by Customer State (Map), and Total Payment Value by Payment Type.

![Page 1 - Sales Performance](dashboard_sales.png)

---

### Page 2 — Order & Delivery Performance
Focuses on order fulfillment, delivery speed, and regional logistics bottlenecks:
* **Key Metrics:** Total Orders (`99,441`), Delivered Orders (`96,478`), Canceled Orders (`625`), Average Delivery Time (`12.50 days`), and Late Delivery Rate (`6.77%`).
* **Visualizations:** Monthly Orders Trend, Orders Distribution by Status, Average Delivery Time by Customer State, and Top 10 States by Late Delivery Rate.

![Page 2 - Order & Delivery Performance](dashboard_delivery.png)

---

## 🗄️ Data Modeling (Constellation Schema)
Instead of loading heavy raw tables into worksheets, all data was loaded directly into the **Power Pivot Data Model** using a **Constellation Schema** (Galaxy Schema):
* **4 Dimension Tables:** `dim_order`, `dim_date`, `dim_product`, `dim_seller`
* **3 Fact Tables:** `fact_order_items`, `fact_payment`, `fact_review`
* **6 Active `1:*` Relationships:** Unidirectional filtering from dimensions to facts, with chronological sorting configured on `Month` via `Month_Num`.

![Power Pivot Data Model](data_model.png)

---

## 🛠️ Methodology & Technical Workflow

### 1. Data Extraction, Quality Audit & ETL (Power Query)
* **Multi-table Ingestion:** Imported 9 raw CSV tables (`orders`, `order_items`, `payments`, `reviews`, `products`, `sellers`, `customers`, `product_category_name_translation`, `geolocation`).
* **Data Quality Audit & Anomaly Correction:**
  * Checked primary key uniqueness across dimensions while preserving legitimate multi-row records in fact tables (`order_items`, `payments`, `reviews`) to prevent aggregation bias.
  * Detected and corrected erroneous values across all tables (such as numeric typos in `city` names and missing/untranslated product categories replaced with `"Unknown"`).
  * Handled `null` values selectively (preserving empty delivery timestamps for canceled/unfulfilled orders).
* **Data Enrichment & Transformations:**
  * Merged `customers` into `dim_order` (`1:1` on `customer_id`) and `product_category_name_translation` into `dim_product` (`1:*`).
  * Built a dynamic **`Dim_Date`** calendar table (2016–2018) in M language (`Year`, `Month_Num`, `Month`, `Year-Month`, `Quarter`, `Day_of_Week`).
  * Standardized date formats and currency fields (`BRL / R$`).

### 2. DAX Calculated Columns & Pivot Table Aggregations
* **DAX Calculated Columns (Power Pivot):**
  * `Delivery_Days`: Calculated actual delivery duration in days using `DATEDIFF` wrapped in `IF(ISBLANK(...))` to exclude undelivered orders.
  * `Is_Late`: Created a binary flag (`1` / `0`) comparing actual delivery date (`order_delivered_customer_date`) against estimated delivery date (`order_estimated_delivery_date`).
* **Pivot Table Calculations:** Built dynamic KPIs and visual summaries using Pivot Table aggregations (`Sum`, `Distinct Count`, and `Average`).

---

## 💡 Key Business Insights
* **Strong Geographic Concentration:** **São Paulo (`SP`)** dominates revenue generation (`R$ 5.20M`), accounting for over 38% of total product sales, followed by Rio de Janeiro (`RJ`) and Minas Gerais (`MG`).
* **Seasonal Peak:** Order volume and sales experienced steady growth throughout 2017, culminating in a major spike in **November 2017 (Black Friday)**.
* **Logistics Bottlenecks in Northern Regions:** While the overall average delivery time is **12.50 days** with a **6.77%** late delivery rate, remote northern states (such as `RR`, `AP`, and `AM`) experience significantly longer transit times and higher delay rates.
* **Payment Preferences:** Credit cards represent the vast majority of total payment volume, followed by *Boleto* (Brazilian cash voucher).

---

## 📂 How to Explore the Project
1. Download the full Excel workbook (`Olist_Ecommerce_Dashboard.xlsx`, 70.1 MB) via Google Drive: **[Download from Google Drive](https://google.com)**
2. Open the file locally in **Microsoft Excel (Windows)** to interact with the **Year** and **State** slicers across both dashboard pages.
