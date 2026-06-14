# 🛒 Retail Sales Analytics Platform

An end-to-end data analytics pipeline that simulates a real-world retail business intelligence system — from relational database design to executive-level dashboards.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557C?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)

---

## 📌 Project Overview

This project models a multi-city Indian retail chain with **8,000 transactions**, **500 customers**, **12 products** across **4 categories**, and **8 store locations**. It demonstrates a complete data engineering and analytics workflow:

```
Raw Data Generation → Relational DB (SQL) → Data Wrangling (Pandas/NumPy) → Visualisation (Matplotlib)
```

---

## 🗂️ Repository Structure

```
retail-sales-analytics/
│
├── retail_sales_analytics.ipynb   # Main notebook (fully executed)
├── README.md                      # This file
└── requirements.txt               # Dependencies
```

---

## 🛠️ Tech Stack

| Layer | Tools & Techniques |
|---|---|
| **Database** | SQLite · DDL schema design · 4-table relational model |
| **SQL** | Multi-table JOINs · GROUP BY · CTEs · Window Functions (`RANK`, `LAG`) |
| **Python** | Data pipeline orchestration · datetime engineering |
| **NumPy** | Vectorised calculations · percentile binning · polynomial fitting · correlation |
| **Pandas** | `read_sql_query` · feature engineering · `groupby/agg` · `pd.cut` · pivot tables |
| **Matplotlib** | 9-panel dark dashboard · heatmap · dual-axis · GridSpec layout |

---

## 📊 Dashboard Preview

The notebook produces a **9-panel business intelligence dashboard** covering:

| Panel | Insight |
|---|---|
| Monthly Revenue + Trend | Revenue trajectory with polynomial trendline |
| Revenue by Category | Horizontal bar — best-performing product lines |
| Revenue vs Profit (dual-axis) | Grouped bar + margin % overlay per category |
| Regional Revenue Share | Pie chart — North / South / West / East breakdown |
| Weekly Heatmap | Day-of-week × week-number revenue intensity |
| Payment Method Mix | Bar chart — UPI, Credit Card, Cash, Wallet, Debit |
| RFM Customer Segments | Champions · Loyal · Needs Attention · At-Risk |
| Discount Impact Scatter | Correlation between discount % and avg order value |
| Age Group × Loyalty Tier | Stacked bar — revenue split across demographics |

---

## 🧠 Key Analytical Concepts

### SQL — Window Functions & CTEs
```sql
WITH monthly AS (
    SELECT STRFTIME('%Y-%m', txn_date) AS month,
           SUM(quantity * unit_price * (1 - discount_pct)) AS revenue
    FROM transactions t JOIN products p ON t.product_id = p.product_id
    GROUP BY month
)
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month)                        AS prev_revenue,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month) * 100, 1)     AS mom_growth_pct
FROM monthly;
```

### NumPy — Vectorised Feature Engineering
```python
df["revenue"] = np.round(df["quantity"] * df["unit_price"] * (1 - df["discount_pct"]), 2)
df["profit"]  = np.round(df["revenue"] - df["quantity"] * df["unit_cost"], 2)
df["margin"]  = np.where(df["revenue"] > 0, df["profit"] / df["revenue"] * 100, 0)
```

### Pandas — RFM Segmentation
```python
rfm = df.groupby("customer_id").agg(
    recency  =("txn_date",  lambda x: (snapshot - x.max()).days),
    frequency=("txn_id",    "count"),
    monetary =("revenue",   "sum")
)
rfm["segment"] = pd.cut(rfm["RFM_score"], bins=[2,5,8,11,15],
                         labels=["At-Risk","Needs Attention","Loyal","Champions"])
```

---

## 📈 Sample Findings

- **Electronics** drives the highest gross revenue; **Books** has the highest volume of units
- **South region** leads in revenue share across all quarters
- **UPI** is the dominant payment method — consistent with Indian market trends
- Discount rate has a **negative correlation** with average order value (steeper discounts = smaller baskets)
- ~10% of customers qualify as **Champions** in RFM scoring, contributing disproportionate LTV

---

## ⚙️ Setup & Usage

### 1. Clone the repo
```bash
git clone https://github.com/your-username/retail-sales-analytics.git
cd retail-sales-analytics
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter
```bash
jupyter notebook retail_sales_analytics.ipynb
```

> The notebook is self-contained — all data is generated synthetically on first run. No external datasets required.

---

## 📦 Requirements

```
numpy>=1.26
pandas>=2.0
matplotlib>=3.7
jupyter>=1.0
nbformat>=5.9
```

Save as `requirements.txt` and install with `pip install -r requirements.txt`.

---

## 🎯 Skills Demonstrated

This project was built to showcase the following in a data analyst / data engineer portfolio:

- **Relational database design** — normalised schema, foreign keys, referential integrity
- **Advanced SQL** — CTEs, window functions, multi-join aggregations
- **Data wrangling** — cleaning, type casting, feature engineering at scale
- **Statistical analysis** — RFM scoring, correlation, trend fitting with NumPy
- **Data visualisation** — publication-quality multi-panel dashboard with custom theming
- **Jupyter workflow** — reproducible, well-documented analytical notebook

---

## 📄 License

MIT — free to use, adapt, and include in your own portfolio.

---

*Built with Python 3.11 · SQLite · NumPy · Pandas · Matplotlib*
