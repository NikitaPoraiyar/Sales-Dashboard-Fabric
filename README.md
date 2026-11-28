# 🚀 Sales Analytics Solution on Microsoft Fabric

An end-to-end data engineering project that turns raw sales data into meaningful business insights, from data ingestion to a secured, interactive Power BI dashboard.

<p align="center">
  <img src="images/02-Dashboard.jpeg" width="90%" alt="Power BI Sales Analytics Dashboard">
</p>

## 📌 Overview

I wanted to understand how raw data transforms into meaningful business insights, so I built a complete solution on Microsoft Fabric:

**HTTP Source → Data Factory → Lakehouse (Bronze → Silver → Gold) → Fabric Warehouse (Star Schema) → Power BI (Direct Lake + RLS)**

## 🔧 What I Built

| Stage | Description |
|-------|-------------|
| 📥 **Ingestion** | Automated Data Factory pipelines ingest sales data from an HTTP source into a Fabric Lakehouse. The source file name is parameterized so the pipeline is reusable. |
| 🥉🥈🥇 **Medallion Architecture** | Bronze, Silver and Gold layers organize raw, cleaned and business-ready data. |
| ⚙️ **Transformation** | PySpark notebooks handle data cleaning, standardization and enrichment. |
| ⭐ **Data Modeling** | Star schema with one fact table and three dimension tables (customer, product, region), served through a Fabric Warehouse. |
| 🔄 **Orchestration** | A master pipeline automates the complete workflow end to end. |
| 📊 **Reporting** | Power BI dashboard using Direct Lake mode. |
| 🔒 **Security** | Row-Level Security (RLS) so each Regional Manager can access only their own region's data. |

## 🏗️ Architecture

```
┌──────────────┐   ┌───────────────┐   ┌────────────────────────────┐   ┌──────────────────┐   ┌─────────────┐
│ HTTP Source  │ → │ Data Factory  │ → │ Lakehouse (lh_sales)       │ → │ Warehouse        │ → │  Power BI   │
│ (Sales CSV)  │   │ Pipeline      │   │ Bronze → Silver → Gold     │   │ (wh_sales)       │   │ Direct Lake │
└──────────────┘   └───────────────┘   └────────────────────────────┘   │ Star Schema      │   │ + RLS       │
                                                                        └──────────────────┘   └─────────────┘
```

### Pipeline Flow

```
CopyRawSalesCSV → Copydatatodelta → TransformBronzeToSilver → BuildGoldLayer → transformsilvertowarehouse
```

The pipeline takes a `Sourcefilename` parameter (default: `sales_data.csv`).

## 🛠️ Tech Stack

`Microsoft Fabric` · `Lakehouse` · `Data Factory` · `PySpark` · `Delta Lake` · `Fabric Warehouse` · `T-SQL` · `Power BI` · `DAX` · `Direct Lake` · `RLS`

## 📁 Repository Structure

```
Sales-Dashboard-Fabric/
├── README.md
├── images/                  # Screenshots
├── Notebooks/               # PySpark notebooks
│   ├── 01_nb_load_to_delta.ipynb
│   ├── 02_nb_transform_bronze_to_silver.ipynb
│   ├── 03_nb_build_tables.ipynb
│   └── 04_nb_build_gold_layer.ipynb
└── Sales report.pbit        # Power BI report template
```

## 📓 Notebooks

| Notebook | Layer | Purpose |
|----------|-------|---------|
| [`01_nb_load_to_delta`](Notebooks/01_nb_load_to_delta.ipynb) | Bronze | Loads raw sales data into Delta tables |
| [`02_nb_transform_bronze_to_silver`](Notebooks/02_nb_transform_bronze_to_silver.ipynb) | Silver | Cleans, standardizes and enriches the data |
| [`03_nb_build_tables`](Notebooks/03_nb_build_tables.ipynb) | Gold | Creates the fact and dimension tables (star schema) |
| [`04_nb_build_gold_layer`](Notebooks/04_nb_build_gold_layer.ipynb) | Gold | Creates the summary Gold table for reporting |

## 🗄️ Data Model

**Lakehouse (`lh_sales`)**

| Layer | Tables |
|-------|--------|
| Bronze | `bronze_sales` |
| Silver | `silver_sales` |
| Gold | `fact_sales`, `dim_customer`, `dim_product`, `dim_region`, `gold_sales_summary` |

**Warehouse (`wh_sales`)** is organized into the schemas `staging`, `analytics`, `reporting` and `dbo`.

### Star Schema

```
            dim_customer
                 │
dim_product ── fact_sales ── dim_region
```

## 📊 Power BI Dashboard (Direct Lake)

- KPI cards: Total Revenue, Total Orders, Total Quantity Sold, Average Revenue per Order
- Monthly revenue and order trends
- Revenue and orders by region
- Product category analysis
- Top 10 customers by revenue
- Slicers for date, month, quarter and year
- Row-Level Security (RLS) by region

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><b>Pipeline Orchestration</b><br><img src="images/01-Pipeline.jpeg" alt="Pipeline"></td>
    <td align="center"><b>Power BI Dashboard</b><br><img src="images/02-Dashboard.jpeg" alt="Dashboard"></td>
  </tr>
  <tr>
    <td align="center"><b>Lakehouse</b><br><img src="images/03-Lakehouse.jpeg" alt="Lakehouse"></td>
    <td align="center"><b>Warehouse</b><br><img src="images/04-Warehouse.jpeg" alt="Warehouse"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>App View</b><br><img src="images/05-AppView.png" alt="App View" width="60%"></td>
  </tr>
</table>

📎 The Power BI report template is included in this repo: [Sales report.pbit](Sales%20report.pbit)

## 💡 Key Learnings

- How different Microsoft Fabric components work together in one ecosystem
- How Medallion Architecture improves data organization and maintainability
- How dimensional modeling creates a structured foundation for analytics
- How pipeline orchestration automates workflows and reduces manual effort
- How Direct Lake and Row-Level Security support efficient and secure reporting
- Building a solution isn't just about making things work, it's about understanding why things break and how to fix them. Debugging schema mismatches and pipeline failures taught me a lot along the way.

## 🚀 What's Next

- Incremental data loads
- Data quality checks
- Further optimization of the solution

## 👤 Author

**Nikita Poraiyar**<br>
[LinkedIn](https://www.linkedin.com/in/nikita-poraiyar-35029622a/)

If you found this project useful, feel free to ⭐ the repo and share your feedback!
