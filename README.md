# Manufacturing Production & Quality Analytics

An end-to-end Data Engineering project built using **Databricks, PySpark, Delta Lake, Auto Loader, Lakeflow Spark Declarative Pipelines, and Databricks AI/BI Dashboards**.

This project implements the **Medallion Architecture (Bronze, Silver, and Gold)** to transform raw manufacturing data into clean, validated, and business-ready datasets for analytics and reporting.

---

## Project Overview

Manufacturing companies generate large volumes of data related to production activities, machine performance, quality inspections, and machine downtime.

The objective of this project is to develop an end-to-end data engineering pipeline that ingests, cleans, validates, transforms, and analyzes manufacturing data to generate meaningful business insights.

### Source Datasets

The project uses four CSV datasets:

- `machines.csv`
- `production.csv`
- `quality_inspections.csv`
- `machine_downtime.csv`

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Databricks | Data engineering and analytics platform |
| PySpark | Data processing and transformations |
| Python | Pipeline development |
| Delta Lake | Reliable data storage |
| Auto Loader | Incremental file ingestion |
| Lakeflow Spark Declarative Pipelines | Data pipeline development |
| Databricks Workflows | Workflow orchestration |
| Databricks AI/BI Dashboards | Data visualization and reporting |

---

## Project Architecture

The project follows the Medallion Architecture, dividing the data processing workflow into three layers.

### 1. Bronze Layer – Raw Data Ingestion

The Bronze layer ingests raw manufacturing CSV files using Databricks Auto Loader.

**Key Operations:**

- Ingest raw CSV datasets.
- Preserve source values as strings.
- Add ingestion timestamps.
- Capture source file names.
- Store ingested data as Delta streaming tables.

**Bronze Tables:**

- `bronze_machines`
- `bronze_production`
- `bronze_quality_inspections`
- `bronze_machine_downtime`

### 2. Silver Layer – Data Cleaning and Validation

The Silver layer processes raw data and prepares it for reliable analytics.

**Key Operations:**

- Remove unnecessary spaces.
- Standardize text fields.
- Convert columns into appropriate data types.
- Validate required fields and business rules.
- Identify duplicate records.
- Separate valid and rejected records.
- Capture validation reasons for rejected records.

**Silver Tables:**

| Dataset | Validated Table | Clean Table | Rejected Table |
|---|---|---|---|
| Machines | `silver_machines_validated` | `silver_machines` | `silver_machines_rejected` |
| Production | `silver_production_validated` | `silver_production` | `silver_production_rejected` |
| Quality Inspections | `silver_quality_inspections_validated` | `silver_quality_inspections` | `silver_quality_inspections_rejected` |
| Machine Downtime | `silver_machine_downtime_validated` | `silver_machine_downtime` | `silver_machine_downtime_rejected` |

### 3. Gold Layer – Business Analytics

The Gold layer contains aggregated and business-ready datasets created from the validated Silver data.

**Gold Tables:**

| Gold Table | Purpose |
|---|---|
| `gold_daily_production` | Daily production analysis |
| `gold_machine_performance` | Machine performance analysis |
| `gold_quality_analysis` | Product quality analysis |
| `gold_downtime_analysis` | Machine downtime analysis |

These tables serve as the foundation for the manufacturing analytics dashboard.

---

## Pipeline Implementation

The project uses **Lakeflow Spark Declarative Pipelines (SDP)** to define and execute the Bronze, Silver, and Gold layers.

**Pipeline Configuration:**

- Target Catalog: `manufacturing`
- Target Schema: `default`
- Execution Mode: Triggered
- Architecture: Medallion Architecture

### Pipeline Screenshot

![Manufacturing Pipeline](Screenshots/Manufacturing_pipeline.png)

---

## Workflow Orchestration

Databricks Workflows is used to orchestrate the execution of the manufacturing analytics pipeline.

**Workflow Name:** `manufacturing_analytics_workflow`

The workflow is designed to:

1. Execute the Lakeflow SDP pipeline.
2. Run data validation checks when configured.
3. Monitor pipeline execution.

---

## Dashboard – Manufacturing Analytics

An interactive **Databricks AI/BI Dashboard** was developed using the Gold-layer tables.

The dashboard consists of three analytical pages.

### Page 1: Production Overview

**Key Performance Indicators:**

- Total Units Produced
- Total Ideal Units
- Output vs Ideal %
- Total Production Runs

**Visualizations:**

- Daily production trend
- Factory-wise production
- Product-wise production
- Product category production

![Production Overview](Screenshots/Production_overview.jpg)

### Page 2: Machine Performance

**Key Performance Indicators:**

- Total Machines
- Total Units Produced
- Total Run Minutes
- Total Downtime Minutes

**Visualizations:**

- Machine-wise production
- Machine performance
- Production line analysis
- Machine-wise downtime

![Machine Performance](Screenshots/Machine_performance.jpg)

### Page 3: Quality and Downtime

**Key Performance Indicators:**

- Total Inspected Units
- Total Defective Units
- Total Good Units
- Defect Rate %

**Visualizations:**

- Defects by product
- Defect type distribution
- Downtime by reason
- Machine-wise downtime

![Quality and Downtime](Screenshots/Quality_and_Downtime.jpg)

---

## Business Questions Addressed

This project helps answer important manufacturing business questions:

1. What is the total production output?
2. How does actual production compare with ideal production?
3. Which factory produces the highest output?
4. Which product category contributes the most to production?
5. Which machine produces the highest output?
6. Which machines experience the most downtime?
7. What is the overall product defect rate?
8. Which defect types occur most frequently?
9. Which products have the highest number of defects?
10. What are the major causes of machine downtime?
11. How many records were rejected during data validation?
12. Do production, quality, and downtime records reconcile correctly?

---

## GitHub Repository Structure

```text
Manufacturing-Production-Quality-Analytics/
│
├── README.md
│
├── Architecture/
│   └── Architecture.png
│
├── Bronze/
│
├── Silver/
│
├── Gold/
│
└── Screenshots/
    ├── Manufacturing_pipeline.png
    ├── Production_overview.jpg
    ├── Machine_performance.jpg
    └── Quality_and_Downtime.jpg
```

## Key Learnings

Through this project, I gained practical experience in:

- Implementing Medallion Architecture.
- Ingesting CSV files using Databricks Auto Loader.
- Building data pipelines using PySpark.
- Cleaning and validating manufacturing datasets.
- Handling duplicate and rejected records.
- Working with Delta Lake tables.
- Developing Lakeflow Spark Declarative Pipelines.
- Orchestrating pipeline execution using Databricks Workflows.
- Creating Gold-layer analytical datasets.
- Building interactive Databricks AI/BI Dashboards.

---

**Project:** Manufacturing Production & Quality Analytics

**Focus Areas:** Data Engineering | PySpark | Databricks | Medallion Architecture | Manufacturing Analytics | Business Intelligence

## Connect With Me

- **LinkedIn:** [Maheeshwar Ravula](https://www.linkedin.com/in/maheeshwar-ravula/)
- **GitHub:** [maheeshwar18](https://github.com/maheeshwar18)
