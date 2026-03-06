# Spotify Azure Data Engineering Lakehouse

## Project Overview
An end-to-end, metadata-driven data pipeline simulating a Spotify analytics environment. This project extracts simulated relational data, processes it through a Medallion Architecture (Bronze, Silver, Gold), and prepares a Star Schema for downstream BI and AI consumers. 

The pipeline features dynamic ingestion, schema evolution handling, and custom Slowly Changing Dimension (SCD) logic to track historical changes accurately.

---

## Tech Stack
* **Cloud Platform:** Azure (Data Factory, ADLS Gen2, Logic Apps)
* **Processing Engine:** Databricks, PySpark (Structured Streaming, Autoloader)
* **Storage & Governance:** Delta Lake, Unity Catalog
* **Database:** Azure SQL Database
* **CI/CD & Templating:** GitHub, Databricks Asset Bundles (DAB), Jinja

---

## Architecture & Data Flow

### 1. Ingestion Layer (Azure Data Factory)
* **Metadata-Driven Pipelines:** Utilized ADF parameterization, arrays, and ForEach loops to dynamically ingest multiple tables using a single pipeline structure.
* **Incremental & Backfill Loads:** Implemented watermark/CDC logic to perform incremental daily loads and backdated backfills for data correction.
* **Alerting:** Integrated Azure Logic Apps via HTTP POST API to send automated email alerts upon pipeline failures.

### 2. Bronze to Silver Layer (Databricks Autoloader)
* **Structured Streaming:** Leveraged Databricks Autoloader to continuously ingest Parquet files from ADLS Gen2 into Unity Catalog managed tables.
* **Schema Evolution:** Implemented robust schema evolution. Any unexpected columns from the source are captured in a `_rescued_data` column to prevent pipeline failures.
* **Code Reusability (DRY):** Built custom Python utility classes to standardize the read/write stream operations across multiple tables.

### 3. Silver to Gold Layer (Custom SCD Logic)
* **Architectural Pivot:** Initially explored Delta Live Tables (DLT) for declarative pipelines. Opted to transition to standard Databricks Notebooks leveraging custom Delta `MERGE` operations to achieve higher customization and fine-grained control over dimension tracking.
* **Dynamic SQL:** Used Jinja templating to generate dynamic SQL queries for metadata-driven transformations.

---

## Data Model (Star Schema)

| Table Name | Type | Processing Logic |
| :--- | :--- | :--- |
| `FactStream` | Fact | Append / Upsert (SCD Type 1) |
| `DimUser` | Dimension | Historical Tracking (SCD Type 2) |
| `DimTrack` | Dimension | Historical Tracking (SCD Type 2) |
| `DimDate` | Dimension | Historical Tracking (SCD Type 2) |

---

## Engineering Highlights & Problem Solving
* **Handling Compute Constraints:** Adapted the Gold layer ETL from managed DLT to standard PySpark notebooks to bypass restrictive serverless compute limits while maintaining data integrity.
* **SCD Type 2 Validation:** Successfully tested the `DimTrack` logic by updating source records and verifying that the Delta tables correctly expired old records (`is_current = false`) and appended the live records.
* **Environment Simulation:** Designed the repository structure with CI/CD in mind, acknowledging how enterprise environments promote code from Dev -> QA -> Prod across different workspaces.

---

## How to Run This Project
1. Clone this repository to your local machine or directly into your Databricks Workspace.
2. Configure your Azure Linked Services (SQL DB to ADLS Gen2) using the provided JSON pipeline definitions.
3. Attach your Databricks workspace to Unity Catalog.
4. Execute the Silver layer utility notebooks to start the Autoloader streams.
5. Run the Gold layer notebooks (`1_FactStream_SCD`, `2_DimUser_SCD`, etc.) sequentially or via a Databricks Workflow Job to process the Star Schema.