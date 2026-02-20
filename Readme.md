# 🏥 Enterprise Clinical Data Pipeline (Medallion Architecture)

## 📌 Project Overview
This project is an industry-grade, event-driven Data Engineering pipeline built natively in **Databricks**. It processes synthetic healthcare data (batch patient records and streaming MRI telemetry) through a strict **Medallion Architecture (Bronze, Silver, Gold)** using **Unity Catalog** for governance and **Delta Lake** for ACID transactions. 

The final output is a Gold-layer Feature Store table designed to power a Machine Learning prognosis model and a real-time ICU Command Center dashboard.

## 🏗️ Architecture & Tech Stack
* **Compute Engine:** Databricks Serverless (Apache Spark / PySpark)
* **Storage & Governance:** Databricks Unity Catalog (Volumes & Managed Tables)
* **Table Format:** Delta Lake
* **Orchestration:** Databricks Workflows (Multi-task DAG)
* **Trigger Mechanism:** Event-Driven (File Arrival Trigger)
* **Data Generation:** Python (`Faker`, `pandas`)

---

## ⚙️ The Medallion Data Flow

### 1. 📥 Landing Zone (Unity Catalog Volumes)
* A Python script generates realistic, timestamped healthcare data:
  * `patients_*.csv` (Batch demographic data)
  * `mri_vitals_*.json` (Streaming high-frequency telemetry)
* Files are dropped into a secure Unity Catalog Volume: `/Volumes/workspace/clinical_bronze/landing_zone/`.

### 2. 🥉 Bronze Layer (Raw & Immutable)
* **Concept:** Append-only historical system of record.
* **Execution:** Uses PySpark and **Databricks Autoloader (`cloudFiles`)** to incrementally ingest raw CSV and JSON files.
* **Lineage:** Automatically captures `_metadata.file_path` and `ingestion_time` for strict auditing.

### 3. 🥈 Silver Layer (Cleaned & Conformed)
* **Concept:** The "True State" of the patient.
* **Data Quality:** Utilizes custom **Python Decorators** to enforce data quality rules (e.g., dropping impossible oxygen levels > 100%).
* **Deduplication:** Applies PySpark `Window` functions to isolate the most recent patient record, preventing ambiguous merge errors.
* **Execution:** Performs an **UPSERT (`MERGE INTO`)** on patient data to maintain Slowly Changing Dimensions (SCD Type 1) without losing historical telemetry streams.

### 4. 🥇 Gold Layer (Aggregated Feature Store)
* **Concept:** Business-level aggregations ready for ML and BI.
* **Execution:** Condenses hundreds of streaming MRI logs into patient-level metrics (`avg_heart_rate`, `avg_oxygen_level`) and joins them with demographic data via Left Join.
* **Output:** A flat, wide `prognosis_features` managed table serving a real-time hospital dashboard.

---

## 🔄 Orchestration (DAG)
The pipeline is fully automated using **Databricks Workflows**. 
It features a multi-task Directed Acyclic Graph (DAG) with strict dependencies:
`Bronze_Ingestion` ➔ `Silver_Processing` ➔ `Gold_Aggregations`

The entire DAG is **Event-Driven**. It is bound to a **File Arrival Trigger**, meaning the pipeline automatically wakes up and executes the moment new data lands in the Unity Catalog volume.

---

## 📊 Business Intelligence (ICU Dashboard)
The Gold layer natively connects to **Databricks Dashboards**, powering an "ICU Command Center" that features:
* **KPI Scorecards:** Total monitored patients and average ICU oxygen levels.
* **The Risk Matrix:** A scatter plot of Heart Rate vs. Oxygen Level to immediately visually identify patients crossing the Hypoxia/Tachycardia threshold.
* **Critical Patient Roster:** A filtered tabular view of high-risk patients.

---

## 🚀 How to Run This Project
1. Clone this repository into your Databricks Workspace via **Git Folders**.
2. Run `00_Setup.sql` to generate the Unity Catalog schemas and volumes.
3. Run `01_Data_Generator.py` to seed the landing zone.
4. Open **Workflows**, create a new Job, and string the notebooks (`02` -> `03` -> `04`) together as dependent tasks.
5. Set the Job Trigger to "File Arrival" pointing to the landing zone volume.
6. Run the Data Generator again to watch the pipeline autonomously execute!