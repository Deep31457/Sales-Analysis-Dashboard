<div align="center">

# 📊 Sales Analysis Dashboard

### An Interactive Business Intelligence Dashboard Built with Power BI

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Calculations-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-ETL-107C41?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> Transform raw sales data into actionable business insights with dynamic, interactive dashboards.

</div>

---

## 📌 Project Overview

This **Sales Analysis Dashboard** is a comprehensive business intelligence solution built using **Power BI Desktop**. It transforms raw transactional data into meaningful insights across sales performance, product profitability, promotional effectiveness, and regional distribution — empowering stakeholders to make data-driven decisions at a glance.

---

## 🎯 Business Objectives

| Objective | Description |
|-----------|-------------|
| 📈 Sales Performance | Analyze overall revenue and sales trends over time |
| 💰 Profitability | Monitor profit margins across products and categories |
| 🏆 Product Insights | Identify top and bottom performing products |
| 🎯 Promotions | Evaluate the impact of discount campaigns on revenue |
| 🗺️ Regional Analysis | Visualize sales distribution by city and geography |
| 📊 KPI Tracking | Track key business metrics through an interactive dashboard |

---

## 📊 Key Performance Indicators

<div align="center">

| KPI | Value |
|-----|-------|
| 💵 Total Sales | **₹122M** |
| 💹 Total Profit | **₹12.2M** |
| 📦 Total Quantity Sold | **7.1K Units** |
| 🛒 Number of Orders | **3.51K** |

</div>

---

## 🗂️ Dashboard Pages

### 📈 Page 1 — Sales Overview
- **Sales Trend by Period** — Line chart showing revenue movement over months/years (2020–2024)
- **Sales by City** — Interactive map visualization for regional insights
- **Profit vs Net Sales** — Scatter/combo chart for margin analysis
- **Average Discount by Promotion** — Bar chart measuring campaign effectiveness
- **Number of Orders KPI Card** — Snapshot of total transactions

### 📦 Page 2 — Product Performance
- **Top 5 Products by Sales** — Highest revenue-generating products
- **Bottom 5 Products by Sales** — Underperforming products needing attention
- **Top 5 Products by Quantity** — Most-sold items by volume
- **Bottom 5 Products by Quantity** — Least-moved inventory
- **Top 5 Products by Profit** — Most profitable product lines
- **Bottom 5 Products by Profit** — Loss-making or low-margin items

### 📊 Page 3 — KPI Dashboard
- **Total Sales Card** — Real-time revenue figure
- **Total Profit Card** — Profit at a glance
- **Total Quantity Card** — Units sold overview
- **Interactive Date Comparison** — Period-over-period analysis slicers

### 📋 Page 4 — Executive Summary
- High-level summary of all critical metrics
- Consolidated view for management and stakeholders
- Period filter for custom date ranges

### 🔍 Page 5 — Transaction Analysis
- **Customer-wise Sales Breakdown** — Individual customer contribution
- **Product-wise Transactions** — SKU-level detail
- **Promotion Details Table** — Discount and promotion mapping
- **Detailed Sales Table** — Full transactional data drill-down

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard creation & visualization |
| **Power Query (M Language)** | Data cleaning, transformation & ETL |
| **DAX** | Calculated columns, measures & KPIs |
| **Data Modeling** | Relationships, star schema design |

---

## 📂 Project Structure

```
Sales-Analysis-Dashboard/
│
├── Dashboard/
│   └── Sales Analysis.pbix          # Main Power BI dashboard file
│
├── Dataset/
│   ├── Sales.csv                    # Sales transaction data
│   ├── Products.csv                 # Product catalog
│   └── Customers.csv                # Customer master data
│
├── Screenshots/
│   ├── Dashboard1.png               # Sales Overview page
│   ├── Dashboard2.png               # Product Performance page
│   ├── Dashboard3.png               # KPI Dashboard page
│   ├── Dashboard4.png               # Executive Summary page
│   └── Dashboard5.png               # Transaction Analysis page
│
├── README.md
└── LICENSE
```

---

## 📷 Dashboard Preview

### 🖼️ Sales Overview
> Sales trends, city map, profit vs net sales, and promotion discounts.

---

### 🖼️ Product Performance
> Top and bottom 5 products ranked by sales, quantity, and profit.

---

### 🖼️ KPI Dashboard
> At-a-glance key metrics with interactive date comparison slicers.

---

### 🖼️ Executive Summary
> Consolidated view for senior stakeholders and management review.

---

### 🖼️ Transaction Analysis
> Granular customer- and product-level transaction detail table.

---

## 📊 Visualizations Used

| Visualization | Usage |
|--------------|-------|
| 📌 KPI Cards | Total Sales, Profit, Quantity, Orders |
| 📈 Line Chart | Sales trend over time |
| 📊 Bar / Clustered Bar | Product comparisons |
| 🔵 Scatter Plot | Profit vs Net Sales analysis |
| 🗺️ Map | Geographic sales by city |
| 📋 Table | Transaction detail view |
| 🎛️ Slicers | Date, product, city filters |

---

## 📁 Dataset

The dataset covers the following dimensions:

- **Date** — Daily transaction dates (2020–2024)
- **Customer** — Customer ID and name
- **Product** — Product name, category, SKU
- **City** — Geographic sales location
- **Quantity** — Units sold per transaction
- **Net Sales** — Revenue after discount
- **Profit** — Net profit per transaction
- **Discount** — Discount amount applied
- **Promotion** — Promotion/campaign name
- **Order ID** — Unique order identifier

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download)

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/Deep31457/Sales-Analysis-Dashboard.git
   ```

2. **Open the dashboard**
   - Navigate to the `Dashboard/` folder
   - Double-click `Sales Analysis.pbix` to open in Power BI Desktop

3. **Refresh the data** *(if needed)*
   - Go to **Home → Refresh** to reload from the dataset files

4. **Explore the dashboard**
   - Use slicers to filter by date, city, product, or promotion
   - Click on visuals to cross-filter across all charts
   - Drill through for detailed transaction-level data

---

## 💡 Key Business Insights

- 🏆 Identified top revenue-generating products contributing to 80% of sales
- 📉 Flagged bottom-performing SKUs for potential discontinuation
- 📍 Mapped city-wise sales hotspots for regional strategy optimization
- 🎯 Measured promotional campaign ROI via average discount analysis
- 📅 Tracked 5-year sales growth trajectory (2020–2024)
- 💹 Correlated profit margins with discount strategies

---

## 🗺️ Roadmap

| Feature | Status |
|---------|--------|
| Sales Overview Dashboard | ✅ Complete |
| Product Performance Analysis | ✅ Complete |
| KPI Dashboard | ✅ Complete |
| Executive Summary | ✅ Complete |
| Transaction Analysis | ✅ Complete |
| Sales Forecasting (ML) | 🔲 Planned |
| Customer Segmentation (RFM) | 🔲 Planned |
| Sales Target vs Actuals | 🔲 Planned |
| Drill-through Reports | 🔲 Planned |
| Mobile Layout | 🔲 Planned |
| Power BI Service Deployment | 🔲 Planned |

---

## 💼 Skills Demonstrated

`Data Cleaning` · `Power Query (ETL)` · `Data Modeling` · `DAX Calculations` · `KPI Design` · `Interactive Dashboard Design` · `Business Intelligence Reporting` · `Sales Analysis` · `Product Performance Analysis` · `Profitability Analysis` · `Data Visualization` · `Geographic Analysis`

---

## 🤝 Contributing

Contributions, suggestions, and feedback are always welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add: your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Deepak Nagwanshi**

[![GitHub](https://img.shields.io/badge/GitHub-Deep31457-181717?style=flat-square&logo=github)](https://github.com/Deep31457)

---

<div align="center">

### ⭐ If this project helped you, please give it a star!

*Built with ❤️ using Power BI*

</div>
