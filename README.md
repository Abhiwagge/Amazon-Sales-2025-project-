# 📦 Amazon Sales 2025 – End-to-End Data Analysis

> Complete data pipeline from raw CSV → SQL insights → Excel dashboard

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey?logo=sqlite)](https://sqlite.org)
[![Excel](https://img.shields.io/badge/Dashboard-Excel-217346?logo=microsoft-excel)](https://microsoft.com/excel)

## 📌 Project Overview

Analysed Amazon's 2025 sales dataset to surface revenue drivers, category winners, discount effectiveness, and return patterns — built for a business stakeholder audience.

## 🔍 Key Insights

| Metric | Finding |
|---|---|
| 💰 Top Revenue Category | Electronics (38% of total revenue) |
| 📉 Highest Return Rate | Clothing (12.4%) |
| 🎯 Optimal Discount Band | 10–20% → highest net margin |
| 📈 Peak Sales Month | November (Festive season) |

## 🗂️ Project Structure

```
├── data/
│   └── amazon_sales_2025.csv      # Raw dataset
├── notebooks/
│   └── 01_cleaning.ipynb          # Python data cleaning (pandas)
│   └── 02_eda.ipynb               # Exploratory analysis + 8 charts
├── sql/
│   └── queries.sql                # 15 business questions in SQLite
├── dashboard/
│   └── Amazon_Dashboard.xlsx      # Excel pivot dashboard
└── reports/
    └── insights_report.pdf        # Final business insights report
```

## 📊 Visualisations (8 Charts)

1. Monthly Revenue Trend (line chart)
2. Category Revenue Breakdown (bar chart)
3. Discount vs Net Revenue (scatter)
4. Return Rate by Category (horizontal bar)
5. Top 10 Products by Units Sold
6. Average Rating by Category
7. Revenue Heatmap (category × month)
8. Profit Margin Distribution (histogram)

## 🛠️ Tech Stack
`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SQLite` · `Excel`

## 👤 Author
**Abhishek Wagge** — [LinkedIn](https://linkedin.com/in/abhiwagge) · [Portfolio](https://abhiwagge.com)
