# 👟 Adidas Sales Analysis Dashboard

This repository hosts an interactive **Power BI Dashboard** designed to analyze Adidas sales data. The project provides a comprehensive view of business performance, focusing on sales trends, product profitability, and customer behavior.

## 📊 Dashboard Overview

The report is structured into three main navigation pages, allowing users to drill down from high-level metrics to granular customer details.

### 1. 🏠 Summary Page
* **High-Level KPIs:** Displays critical metrics at a glance:
    * **Total Sales:** 2.30M
    * **Total Quantity:** 38K units
    * **Total Profit:** $286.40K
* **Category Analysis:** A pie chart breaking down sales by **Technology**, **Furniture**, and **Office Supplies**.
* **Profit Trends:** A line chart visualizing "Sum of Profit by Product Name" to identify high-performing items.
* **Filtering:** Interactive slicers to filter data by specific categories.

### 2. 📦 Product Details
* **Time Series Analysis:** Tracks sales performance over time (Years, Quarters, Months) to identify seasonal trends and growth spikes (e.g., peak sales around 2017).
* **Profit vs. Sales:** Bar charts comparing sales volume against profit margins to highlight the most lucrative price points.
* **Discount Impact:** visualizes how discount strategies correlate with total sales volume.

### 3. 👥 Customer Insights (N_Customers)
* **Top Performers:** Ranked lists of customers based on:
    * **Profit Generation** (e.g., Tamara Chand, Raymond Buch)
    * **Quantity Purchased**
    * **Sales Volume**
* **Dynamic Filtering:** Includes a **Discount Range Slicer** allowing users to analyze customer segments based on the discounts they received.
* **Sub-Category Trends:** An area chart showing the count of sub-categories sold.

---

## 🛠️ Tech Stack & Features
* **Tool:** Microsoft Power BI Desktop
* **Interactivity:**
    * **Navigation Buttons:** Custom buttons (Summary, Product_Detail, N_Customers) for seamless page switching.
    * **Cross-Filtering:** Clicking on a visual (e.g., a specific Category) automatically filters all other charts on the page.
    * **Dynamic Slicers:** Date hierarchies and numerical range sliders.
* **Data Visualization:** Uses a mix of Donut Charts, Stacked Bar Charts, Line Graphs, and Tables.

## 📂 Dataset
The analysis is based on a retail dataset including variables such as:
* Order Date & Ship Date
* Customer Name & ID
* Product Category & Sub-Category
* Sales, Quantity, Discount, and Profit metrics
