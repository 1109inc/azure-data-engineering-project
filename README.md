# Azure Data Engineering Project: AdventureWorks ETL Pipeline

## Overview

This project demonstrates an end-to-end **Data Engineering pipeline** on Azure using the **Medallion Architecture** (Bronze → Silver → Gold) to ingest, transform, and serve data from raw sources to analytics-ready datasets.

The pipeline processes **AdventureWorks sample datasets** from GitHub into Azure Data Lake, applies transformations in Azure Databricks, and exposes curated datasets via Azure Synapse Analytics for visualization in Power BI.

---

## Architecture & Data Flow

```
             GitHub (Raw CSV)
                    ↓
    [Linked Service: HTTP in Azure Data Factory]
                    ↓
Azure Data Factory: Copy Data Activity (Dynamic Pipeline)
                    ↓
    Bronze Layer: Raw data in ADLS Gen2
                    ↓
    Azure Databricks: Transformations (PySpark)
                    ↓
    Silver Layer: Curated Parquet/Delta data in ADLS Gen2
                    ↓
    Azure Synapse Analytics: Views & External Tables
                    ↓
        Gold Layer: Analytics-ready data
                    ↓
    Power BI: Reports & Visualizations
```

---

## Tools & Technologies

- **Azure Data Factory (ADF)** – ETL orchestration, dynamic pipelines, parameterization using `git.json`.
- **Azure Data Lake Gen2 (ADLS)** – Storage for Bronze, Silver, and Gold layers.
- **Azure Databricks (Pyspark)** – Data transformations, aggregations, and simple visualizations.
- **Azure Synapse Analytics** – Serverless SQL pool, views, external tables, and metadata management (Lakehouse approach).
- **Power BI** – Connected to Synapse to build dashboards and KPIs.
- **Python & Pyspark** – For data transformation and manipulation.
- **JSON Config** – Parameterization of pipelines for multiple files.

---

## Key Features & Highlights

1. **Dynamic Pipeline**:

   - Uses **parameters and ForEach activity** in ADF to process multiple CSV files automatically.
   - `git.json` config file stores relative URLs, folder names, and filenames.

2. **Medallion Architecture Implementation**:

   - **Bronze Layer**: Raw CSV ingestion from GitHub.
   - **Silver Layer**: Transformed, cleaned, and enriched data in Parquet/Delta format.
   - **Gold Layer**: Curated datasets for analytics and reporting.

3. **Databricks Transformations**:

   - Example transformations:
     - `concat_ws` for full names
     - Split SKU/ProductName columns
     - Calculations and aggregations on sales data
   - Leveraged **Pyspark write API** to store data efficiently in Silver layer.

4. **Synapse Analytics**:

   - Created **views** and **external tables** on top of Silver layer data.
   - Implemented **lakehouse architecture**: Metadata abstraction on data in ADLS.
   - Used `OPENROWSET` and `CREATE EXTERNAL TABLE AS SELECT (CETAS)`.

5. **Power BI Integration**:
   - Connected via **Serverless SQL endpoint**.
   - Built sample **line charts, KPIs, and area charts** directly from Gold layer external tables.

---

## Project Structure

```
azure-data-engineering-project/
│
├─ pipeline/
│ └─ dynamicGitToRaw.json # ADF pipeline JSON
│
├─ notebooks/
│ └─ databricks_notebook.ipynb # Transformations & analysis
│
├─ sql/
│ ├─ create_views.sql # Gold layer views
│ ├─ external_tables.sql # CETAS & external tables
│ └─ create_schema.sql # Gold layer schema
│
├─ config/
│ └─ git.json # Pipeline parameterization config
│
├─ dashboard/
│ └─ AdventureWorks.pbix # Sample Power BI dashboard
│
└─ README.md
```

---

## Learning Outcomes

- Hands-on experience with **Azure cloud services** for data engineering.
- Designing **scalable ETL pipelines** using ADF, Databricks, and Synapse Analytics.
- Implementing **dynamic pipelines** with parameterization and looping.
- Understanding the **Medallion architecture** and its practical implementation.
- Working with **structured (Parquet/Delta) and semi-structured data**.
- Exposing curated datasets to BI tools like Power BI.
- Knowledge of **role-based access**, credentials, and managed identities in Azure.

---

## How to Use

1. **Pipeline Execution**: Import `DynamicGitToRaw.json` in ADF and run.
2. **Databricks Notebook**: Open `silver_layer.ipynb` and attach to cluster to run transformations.
3. **Synapse Analytics**: Execute SQL scripts in `sql/` folder to create views and external tables.
4. **Power BI**: Connect using Synapse serverless SQL endpoint and load Gold layer tables.

---

## Notes

- `git.json` is used for dynamic iteration; you can modify it to include more datasets.
- Silver and Gold layers use **Parquet/Delta format** for optimized storage and query performance.
- Pipeline, transformations, and BI dashboards are modular and reusable.

---

## Author

**Pragat Sharma** – Aspiring Data Analyst / Data Engineer  
[Linkedin](https://www.linkedin.com/in/pragat-sharma-a9a868222/)  
[Github](https://github.com/1109inc)
