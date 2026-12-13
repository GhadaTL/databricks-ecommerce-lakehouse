# Databricks Lakehouse – Data Ingestion & Quality Management

**Personal Project | Data Engineering & Business Intelligence**

## 1. Project Overview

This project focuses on designing and implementing an end-to-end Lakehouse architecture using **Databricks and Delta Lake** to manage e-commerce data.

The objective is to build a reliable data platform capable of ingesting raw data, ensuring data quality, handling historical changes, and preparing analytical datasets for business intelligence.

The project follows the **Medallion Architecture (Bronze, Silver, Gold)** to progressively transform raw data into clean, structured, and analytics-ready information.

## 2. Dataset Context

The project uses a simulated e-commerce dataset representing the main activities of an online retail business.

It combines several data sources describing customers, products, transactions, exchange rates, and website sales events.

| Dataset | Description |
|---|---|
| `Clients.csv` | Customer information, including IDs, names, cities, countries, segments, and registration dates. |
| `Produits.csv` | Product information, including product IDs, names, categories, prices, currencies, and stock levels. |
| `Ventes.csv` | Historical sales transactions, including customer and product references, dates, quantities, amounts, and currencies. |
| `Taux_change.csv` | Daily exchange rates between EUR, USD, and TND. |
| `Ventes_stream.json` | JSON events representing incoming website sales activity. |

### Dataset Characteristics

The source data contains realistic data quality challenges:

- Duplicate customer records.
- Inconsistent country, city, category, and currency formats.
- Missing values and incomplete sales records.
- Invalid dates and inconsistent transaction information.
- Negative quantities representing product returns.
- Batch datasets combined with incoming JSON sales events.

These challenges make the dataset suitable for demonstrating data ingestion, transformation, validation, and quality management.

**Note:** Original transaction amounts and currencies are preserved. No currency conversion is applied in the current implementation.

## 3. Project Architecture

The platform follows the Medallion Architecture:

**Bronze → Silver → Gold**

### Bronze Layer – Raw Data Ingestion

The Bronze layer stores raw data ingested from CSV and JSON sources.

- Used Databricks Auto Loader for file ingestion.
- Ingested batch datasets and JSON sales events.
- Stored data in Delta tables.
- Added ingestion metadata such as source file, ingestion timestamp, and batch ID.

### Silver Layer – Data Cleaning & Quality Management

The Silver layer transforms raw data into clean and standardized datasets.

- Removed or handled duplicate records.
- Standardized country, city, category, and currency values.
- Converted data types and validated records.
- Identified missing and invalid values.
- Classified negative-quantity transactions as returns.
- Implemented quarantine tables to isolate invalid records.
- Applied SCD Type 2 to maintain customer history.

### Gold Layer – Analytical Data Modeling

The Gold layer provides structured data for business intelligence and analytics.

Implemented a Star Schema containing:

- `fact_ventes`: Sales transactions and analytical measures.
- `dim_clients_current`: Current customer information.
- `dim_produits`: Product information.

Additional operations:

- Created analytical datasets for sales reporting.
- Applied Delta Lake OPTIMIZE and ZORDER techniques.
- Explored Delta Lake transaction history and Time Travel.

## 4. Technologies Used

| Category | Technologies |
|---|---|
| Cloud Data Platform | Databricks |
| Data Storage | Delta Lake |
| Data Architecture | Medallion Architecture |
| Data Ingestion | Auto Loader, Spark Structured Streaming |
| Data Processing | Apache Spark, PySpark, SQL |
| Data Quality | Validation rules, Quarantine |
| Historical Tracking | SCD Type 2, MERGE INTO |
| Data Modeling | Star Schema |
| Analytics & BI | Databricks SQL, AI/BI Dashboards, Genie |
| Version Control | Git, GitHub |

## 5. Repository Structure

```text
databricks-ecommerce-lakehouse/
│
├── notebooks/
│   ├── 01_bronze_ingestion.py
│   ├── 02_silver_transformations.py
│   └── 03_gold_layer.sql
│
├── dashboard/
│   └── screenshots
│
├── docs/
│   └── screenshots
│   
│
├── README.md
└── .gitignore
```

## 6. Key Results

The implemented pipeline produced the following results:

| Layer / Table | Records |
|---|---:|
| Bronze Clients | 542 |
| Bronze Products | 100 |
| Bronze Sales | 8,100 |
| Bronze Exchange Rates | 2,190 |
| Bronze Streaming Events | 200 |
| Silver Valid Products | 100 |
| Silver Prepared Sales | 7,522 |
| Silver Quarantined Sales | 578 |
| SCD Type 2 Customer Versions | 501 |
| Gold Fact Sales | 6,763 |
| Gold Current Customers | 500 |
| Gold Products | 100 |

*Counts reflect the current implementation and may change as the pipeline evolves.*

## 7. Business Intelligence

The Gold layer is designed to support e-commerce sales analysis through dashboards and analytical queries.

Planned dashboard indicators include:

- Total sales revenue, separated by currency.
- Number of sales transactions.
- Average basket value.
- Return rate.
- Monthly and yearly sales trends.
- Sales performance by product category.
- Top 5 customers by revenue.

AI/BI Genie can additionally support natural-language questions about the analytical datasets.

## 8. Project Objectives

The main objectives are to:

- Design a scalable Lakehouse architecture.
- Develop reliable batch and streaming ingestion workflows.
- Improve data reliability through quality checks and quarantine mechanisms.
- Maintain historical customer information using SCD Type 2.
- Build analytics-ready data models.
- Support business intelligence through Delta Lake and Databricks SQL.

## 9. Project Status

This project is being developed incrementally. Some planned features, including continuous streaming processing, incremental SCD Type 2 updates, and the final BI dashboard, are still being completed.

## 10. Author

**Ghada TLILI**  
Final-Year Engineering Student – Data Engineering & Data Science  
ENET'Com 