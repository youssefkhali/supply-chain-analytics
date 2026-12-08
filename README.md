# 📊 Nykaa Supply Chain & Logistics Analysis (Power BI)

![Project Infographic](Screenshot%202026-12-08%20131407.png)

## 📌 Project Overview
An end-to-end Power BI dashboard analyzing manufacturing performance, supplier quality, inventory health, and shipping logistics across **100 SKUs**, **5 suppliers**, and **4 transport modes**, built on a **Star Schema** data model.

## 💡 Key Business Insights
* **Regional Revenue Concentration:** Mumbai and Kolkata generate **47.58%** of total revenue (`577.60K`).
* **Supplier Quality Risks:** **Supplier 4** and **Supplier 5** record the highest defect rates, inspection failures (`36%` overall), and manufacturing lead times.
* **Inventory & Shipping Optimization:** Identified **27 critical/out-of-stock SKUs** requiring immediate restocking and reallocated air freight to high-priority items to reduce logistics costs (`52.92K`).

## 🛠️ Tools & Techniques
* **Power BI Desktop** (DAX Measures, Custom Tooltips, Bookmarks, Conditional Formatting)
* **Data Modeling:** Star Schema (`Fact_supplychain` + 4 Dimension tables)
* **AI Visuals:** Decomposition Tree for root-cause inspection failure analysis
