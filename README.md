## 📌 Project Overview

This project demonstrates how to build a modern Data Warehouse using SQL Server by integrating data from CRM and ERP systems.

The project follows the Medallion Architecture:

- Bronze Layer – Raw data ingestion
- Silver Layer – Data cleaning and transformation
- Gold Layer – Business-ready analytical data

The final output is optimized for reporting, business intelligence, and analytics.

---

## 🏗️ Data Architecture

```
Source Systems
      │
      ▼
+----------------+
| Bronze Layer   |
| (Raw Data)     |
+----------------+
      │
      ▼
+----------------+
| Silver Layer   |
| (Clean Data)   |
+----------------+
      │
      ▼
+----------------+
| Gold Layer     |
| (Analytics)    |
+----------------+
```

---

## 📂 Project Structure

```
sql-data-warehouse-project/
│
├── 00_setup/
│
├── 01_datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── 02_docs/
│
├── 03_scripts/
│   ├── init_database.sql
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
└── 04_tests/
```

---

## ⚙️ Technologies Used

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- SQL
- CSV Files
- ETL Process

---

## 🚀 Project Workflow

### Bronze Layer
- Load raw CRM and ERP CSV files.
- Store source data without modifications.

### Silver Layer
- Remove duplicate records.
- Handle NULL values.
- Standardize data.
- Clean and transform data.

### Gold Layer
- Create dimension tables.
- Create fact tables.
- Build Star Schema.
- Prepare data for reporting and analytics.

---

## 📊 Features

- ETL Pipeline
- Data Cleaning
- Data Validation
- Data Integration
- Star Schema Modeling
- Business-ready Data Warehouse

---

## 📁 Data Sources

The project uses data from:

- CRM System
- ERP System

Both datasets are imported from CSV files.

---

## 🎯 Project Objectives

- Build a scalable SQL Server Data Warehouse.
- Integrate data from multiple systems.
- Improve data quality.
- Create an analytical data model.
- Enable business reporting and decision-making.

---

## 🧪 Testing

Quality checks are included to validate:

- Data Completeness
- Duplicate Records
- NULL Values
- Data Consistency
- Referential Integrity

---

## 📌 Requirements

- SQL Server
- SQL Server Management Studio (SSMS)

---

## 📄 License

This project is licensed under the MIT License.

