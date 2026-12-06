# TAS Service Requests — Databricks Medallion Pipeline

## Overview
I previously analyzed this 196,973-row City of Toronto Open Data dataset (*Service Requests and Complaints since 2023*) locally using Python and Pandas. I rebuilt the workflow in **Databricks Free Edition** to get hands-on practice migrating local analytics scripts into a Lakehouse architecture using **Unity Catalog Volumes**, **Delta Lake**, **PySpark**, and **Spark SQL**.

## Architecture
`Raw CSV (Unity Catalog Volume)` → `Bronze (Raw Delta Table)` → `Silver (Cleaned + Automated DQ Checks)` → `Gold (SQL Serving Layer)`

* **Bronze (`bronze_service_requests`):** Ingests the raw 196,973-row CSV from a Unity Catalog Volume, sanitizes column names for Delta Lake compatibility, and appends an `_ingested_at` metadata timestamp. Preserves raw records for auditability and replayability.
* **Silver (`silver_service_requests`):** Standardizes string casing and whitespace, deduplicates on `request_id`, filters null keys, and enforces automated data quality assertions (non-empty table, zero null IDs, 100% key uniqueness, and valid `Activity_Year` range) before writing to Delta.
* **Gold (`gold_annual_service_demand`):** Uses Spark SQL to aggregate annual request volumes by `Activity_Year`, `Mobile_Enforcement`, and `SR_Type` into a serving-layer table ready for BI reporting (e.g., Power BI).

## Source Data Notes
* **Upstream Naming Quirks:** Certain `SR_Type` values (such as `COYOT RESPONSE`) reflect legacy character/code formatting from the upstream Chameleon shelter management system. These are preserved as-is in Bronze and standardized for consistent grouping in Silver without altering source category codes.

## Tech Stack
* **Platform & Storage:** Databricks Free Edition, Unity Catalog Volumes, Delta Lake
* **Processing:** PySpark, Spark SQL
