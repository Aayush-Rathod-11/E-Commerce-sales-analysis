# E-Commerce-Sales-Analysis

**Project 01 — PlutoAcademy Data Analytics Internship (Week 2)**

An end-to-end analysis of the Olist Brazilian E-Commerce dataset: data cleaning, 5 core business questions, 6 visualizations, a Power BI dashboard, and a business insights report with actionable recommendations.

## Problem Statement

As a Data Analyst at an e-commerce company, the task is to analyze 12+ months of sales data to identify trends, compare categories and regions, build a management dashboard, and deliver a business insights report with 5 actionable recommendations.

## Key Results

| KPI | Value |
|---|---|
| Total Revenue | R$13,181,027 |
| Total Orders | 96,211 |
| Top Category | Health & Beauty |
| Best Month | November 2017 (Black Friday) |
| Top Region | São Paulo (SP) — 38.4% of revenue |

## Repo Structure

```
├── E-commerce-sales-Analysis.ipynb   # full analysis: cleaning → sales questions → charts
├── data/
│   ├── olist_*.csv                    # raw Kaggle dataset files
│   └── processed/
│       └── master_sales_data.csv      # cleaned, merged master table
├── visuals/                           # 6 exported charts (bar, line, regional bar,
│                                       #   histogram, pie, heatmap)
├── dashboard/
│   ├── ecommerce_dashboard.pbix        # Power BI dashboard file
│   └── Screenshot.png                  # dashboard preview
└── report/
    └── business_insights_report.md     # 5 numbered insights + recommendations
```

## Notebook Contents

1. **Data Cleaning** — load 5 raw CSVs, handle missing values, fix data types, filter to delivered orders in a complete date window, merge into one master sales table (every decision documented inline)
2. **Sales Analysis** — answers 5 questions: top category by revenue, peak sales month, best-performing region, AOV trend, and review score distribution
3. **Visualizations** — 6 charts: revenue by category (bar), monthly trend (line), regional sales (bar), order value distribution (histogram), review scores (pie), category × month (heatmap)

## Dashboard

Built in Power BI (`dashboard/ecommerce_dashboard.pbix`) with 4 headline KPIs (total revenue, total orders, top category, best month) plus all 6 charts on a single page. See `dashboard/Screenshot.png` for a preview if you don't have Power BI installed.

## Business Insights Report

See [`report/business_insights_report.md`](report/business_insights_report.md) for the full write-up — 5 numbered insights, each backed by a specific chart/finding and paired with a business recommendation, plus a note on the most surprising finding in the data.

## Dataset

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, free).

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook E-commerce-sales-Analysis.ipynb
```

Run all cells top to bottom — the notebook regenerates `data/processed/master_sales_data.csv` and all 6 charts in `visuals/`.

## Author

Aayush Rathod