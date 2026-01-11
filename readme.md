# Online Retail Sales Analysis

## 📌 Project Overview
This project analyzes an **online retail dataset** to understand sales performance, customer behavior, and revenue drivers. The goal is to transform raw transactional data into **clear business insights** that can support decision-making.

---

## 📂 Project Structure

```
project/
│
├── data/
│   ├── raw/
│   │   └── online_retail_II.xlsx
│   └── processed/
│       └── cleaned_sales.csv
│
├── notebooks/
│   ├── 01_data_loading_cleaning.ipynb
│   ├── 02_eda_kpis.ipynb
│   ├── 03_visualizations.ipynb
│   ├── 04_revenue.ipynb
│   ├── 05_top_products_pareto_analysis.ipynb
│   └── 06_pareto_chart.ipynb
│
├── images/
│   ├── monthly_trend.png
│   ├── top_products.png
│   ├── top_countries.png
│   └── pareto_chart.png
│
└── README.md
```

---

## 🧠 Notebook Explanation (What Each File Does)

### 1️⃣ Data Loading & Cleaning
- Loads raw Excel data
- Handles missing values
- Removes canceled orders
- Creates clean, reliable dataset
- Output: `cleaned_sales.csv`

---

### 2️⃣ EDA & KPIs
- Exploratory Data Analysis
- Key metrics:
  - Total Revenue
  - Total Orders
  - Unique Customers
  - Average Order Value

---

### 3️⃣ Visualizations
- Monthly sales trend
- Top products by revenue
- Top countries by revenue
- Outputs saved in `/images`

---

### 4️⃣ Revenue Analysis
- Revenue distribution
- Revenue over time
- High vs low contribution segments

---

### 5️⃣ Pareto Analysis (Top Products)
- Identifies products contributing most to revenue
- Applies **80/20 rule**
- Shows that small % of products drive most revenue

---

### 6️⃣ Pareto Chart
- Visual representation of Pareto principle
- Cumulative revenue line
- Helps business focus on high-impact products

---

## 📊 Key Insights (High Level)
- Revenue is concentrated in a small number of products
- Certain countries dominate total sales
- Clear seasonal trends in monthly revenue

---

## 🎯 Business Value
This analysis helps businesses:
- Focus on high-revenue products
- Optimize inventory
- Identify key markets
- Improve strategic planning

---

## 🛠 Tools Used
- Python
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 🚀 Next Steps (Optional)
- Build dashboard (Power BI / Tableau)
- Add customer segmentation (RFM)
- Deploy as portfolio project
