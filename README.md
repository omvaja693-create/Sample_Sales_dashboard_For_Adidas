# 👟 Adidas Sales Analysis Dashboard

An interactive **Power BI Dashboard** built to analyze Adidas sales performance — sales trends, product profitability, and customer behavior — all in one clean, click-through report. 📊✨

![Adidas Sales Dashboard Summary Page](sample%20sales%20report%20view.PNG)

---

## 🎯 Project Highlights

| Metric | Value |
|---|---|
| 💰 **Total Sales** | 2.30M |
| 📦 **Total Quantity** | 38K units |
| 📈 **Total Profit** | $286.40K |
| 🏷️ **Max Discount** | 0.80 |

---

## 🧭 Dashboard Pages

The report is built as a 3-page navigable experience, so users can drill from high-level KPIs all the way down to individual customer detail.

### 1. 🏠 Summary Page
- **High-level KPIs** — Total Sales, Total Quantity, Total Profit at a glance
- 🥧 **Category Breakdown** — pie chart split across **Technology**, **Furniture**, and **Office Supplies**
- 📉 **Profit Trends** — "Sum of Profit by Product Name" line chart to spot top performers
- 🎛️ **Interactive Slicers** — filter everything by category in one click

### 2. 📦 Product Details
- ⏱️ **Time Series Analysis** — sales performance by Year, Quarter, and Month, surfacing seasonal spikes (peak around 2017)
- 💹 **Profit vs. Sales** — bar charts comparing volume against margin to find the most lucrative price points
- 🏷️ **Discount Impact** — visualizes how discounting strategy correlates with sales volume

### 3. 👥 Customer Insights (N_Customers)
- 🏆 **Top Performers** — ranked by Profit (e.g. Tamara Chand, Raymond Buch), Quantity, and Sales
- 🎚️ **Dynamic Filtering** — Discount Range Slicer to segment customers by discount received
- 📊 **Sub-Category Trends** — area chart tracking sub-category sales counts

---

## 🛠️ Tech Stack & Features

- **Tool:** Microsoft Power BI Desktop
- **Navigation:** Custom buttons (`Summary`, `Product_Detail`, `N_Customers`) for seamless page switching 🔘
- **Cross-Filtering:** Click any visual (e.g. a Category) to auto-filter every other chart on the page 🔗
- **Dynamic Slicers:** Date hierarchies + numerical range sliders 🎚️
- **Visuals:** Donut charts, stacked bar charts, line graphs, and tables 📈

---

## 📂 Dataset

The analysis runs on a retail dataset including:
- 📅 Order Date & Ship Date
- 🙋 Customer Name & ID
- 🗂️ Product Category & Sub-Category
- 💵 Sales, Quantity, Discount, and Profit metrics

---

## 📁 Repo Structure
```
Sample_Sales_dashboard_For_Adidas/
├── sales sample data.pbix          # Power BI source file
├── Sample - Superstore.csv         # Raw dataset
├── sample sales report view.PNG    # Dashboard screenshot (desktop)
├── mobile view sample sales data.PNG  # Dashboard screenshot (mobile)
└── README.md
```

---

⭐ If you find this dashboard useful, consider starring the repo!
