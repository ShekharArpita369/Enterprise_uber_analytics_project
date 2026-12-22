
# Enterprise Uber Analytics Data Platform

**An End-to-End Data Engineering and Business Intelligence Project**

Designed and Developed by **Arpita Shekhar**

---

## Project Overview

Enterprise Uber Analytics is an end-to-end data engineering platform that transforms multi-source transportation data into a structured, analytics-ready data warehouse.

The project implements Medallion Architecture (Bronze, Silver, Gold) to manage data ingestion, transformation, validation, dimensional modelling, and business intelligence.

### Architecture

```text
Multiple Data Sources
        |
Python Ingestion
        |
Bronze Layer
        |
Data Validation
        |
Silver Layer
        |
Data Enrichment
        |
Gold Layer
        |
Analytics Marts
        |
Power BI
```

## Key Features

- Multi-source data ingestion (Parquet, CSV, JSON, XML).
- ETL/ELT pipelines using Python and Pandas.
- Medallion Architecture implementation.
- Data cleaning, validation, and standardization.
- PostgreSQL data warehouse.
- Star schema with fact and dimension tables.
- Slowly Changing Dimensions (SCD Type 1 and Type 2).
- Apache Airflow pipeline orchestration.
- Docker-based environment.
- Analytics marts for revenue and driver performance.
- Power BI dashboard for business insights.

## Data Architecture

| Layer | Description |
|---|---|
| Bronze | Raw source data with ingestion metadata |
| Silver | Cleaned, validated, and standardized data |
| Gold | Dimensional warehouse and analytics marts |

### Data Warehouse Model

**Fact Table**
- `gold.fact_trip`

**Dimension Tables**
- `gold.dim_driver`
- `gold.dim_customer`
- `gold.dim_weather`
- `gold.dim_date`

**Analytics Marts**
- `gold.revenue_mart`
- `gold.driver_performance_mart`

## Data Sources

| Dataset | Format | Purpose |
|---|---|---|
| NYC TLC Yellow Taxi | Parquet | Trip transactions |
| Driver Dataset | JSON | Driver information |
| Customer Dataset | XML | Customer information |
| Weather Dataset | CSV | Weather conditions |

### Dataset Volume

- 2.69M+ trip records
- 5,000 driver records
- 5,000 customer records
- 366 weather records

## Pipeline Orchestration

Apache Airflow manages the end-to-end pipeline through the DAG:

`enterprise_uber_analytics_pipeline`

Pipeline stages:

1. Data ingestion
2. Data transformation
3. Data validation
4. Trip enrichment
5. Dimension loading
6. Fact table loading
7. Analytics mart creation

## Business Intelligence

The Power BI dashboard provides insights into:

- Total revenue and trip volume
- Average fare and trip distance
- Revenue trends
- Weekend vs. weekday analysis
- Driver performance and ratings
- Driver revenue contribution

**Dashboard:** `Uber_anallytics_dashboard.pbix`

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, Pandas |
| Database | PostgreSQL |
| Query Language | SQL |
| Orchestration | Apache Airflow |
| Containerization | Docker, Docker Compose |
| Data Quality | Great Expectations |
| Data Modelling | Star Schema, SCD |
| BI and Visualization | Power BI |
| Connectivity | SQLAlchemy, psycopg2 |
| Version Control | Git, GitHub |

## Project Structure

```text
Enterprise_uber_analytics/
|
├── airflow/
│   └── dags/
├── agentic_ai/
├── config/
├── data/
├── docs/
├── gx/
├── scripts/
│   ├── ingestion/
│   ├── transformations/
│   ├── validation/
│   ├── warehouse/
│   ├── scd/
│   └── testing/
├── sql/
├── utils/
|
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── requirements-docker.txt
├── Uber_anallytics_dashboard.pbix
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/ShekharArpita369/Enterprise_uber_analytics_project.git

cd Enterprise_uber_analytics_project
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Start Docker Services

```bash
docker compose build
docker compose up -d
```

### 4. Check Running Containers

```bash
docker compose ps
```

### 5. Run the Pipeline

Open the Airflow UI and trigger:

`enterprise_uber_analytics_pipeline`

### 6. Open the Dashboard

Open `Uber_anallytics_dashboard.pbix` in Power BI and configure the PostgreSQL connection if required.

**Note:** Configure environment variables, database credentials, and Airflow dependencies before running the pipeline.

## Author

**Arpita Shekhar**

- GitHub: [ShekharArpita369](https://github.com/ShekharArpita369)
- Project Repository: [Enterprise Uber Analytics Data Platform](https://github.com/ShekharArpita369/Enterprise_uber_analytics_project)

---

**From Raw Mobility Data to an Analytics-Ready Enterprise Data Warehouse.**
