# ⚡ EV Charging Intelligence

A data warehouse and Power BI solution for an electric-vehicle charging network in Islamabad and Rawalpindi.

*Data Warehouse and Business Intelligence project, Institute of Space Technology, Islamabad. Submitted to Ms. Ifrah Mahnoor.*

> **Note:** All data is synthetic. No real network, customer or vehicle is represented.

## Overview

The project turns raw charging records into insights on demand, energy, revenue, charger uptime and data quality. It covers 14 stations and 50 chargers from 1 December 2025 to 30 November 2026.

**Pipeline:** Python generator → MySQL source → Staging and validation → Star schema → Reporting views → Power BI

## Key results

| Metric | Value |
|---|---|
| Charging sessions | 34,062 |
| Energy delivered | 629,962.78 kWh |
| Estimated revenue | PKR 44.42 million |
| Charger availability | 99.27% |
| Average session duration | 86.30 minutes |
| Rejected rows | 1,362 (3.84%) |
| Peak demand | 17:00 to 22:00 |

##WebPage
## Overview
![Overview](html_page_images/website-1-overview.png)


## Pipeline
![Pipeline](html_page_images/website-2-pipeline.png)



## Data Model
![Data Model](html_page_images/website-3-data-model.png)

## ETL And QQuality
![ETL And QQuality](html_page_images/website-4-etl-and-quality.png)

## Dashboard
![Dashboard](html_page_images/website-5-dashboards.png)

## Olap Explorer
![Olap Explorer](html_page_images/website-5-dashboards.png)

## SQL Queries
![SQL Queries](html_page_images/website-7-sql.png)

## Team Task Distribution
![Task Distribution](html_page_images/website-8-team.png)



### Overview
![Overview](images/dashboard-1.png)
                   

### Station performance
![Station performance](images/dashboard-2.png)

### Charger availability
![Charger availability](images/dashboard-3.png)

### Data quality
![Data quality](images/dashboard-4.png)

## Data model

- **Source tables:** Station, Charger, ChargingSession, Tariff, ChargerAvailability
- **Facts:** FactChargingSession, FactChargerAvailability
- **Dimensions:** DimDate, DimTime, DimStation, DimCharger
- **Procedures:** `sp_RunETL` calls `sp_LoadStagingReference`, `sp_ValidateSessions`, `sp_LoadDimensions` and `sp_LoadFact`

## Data quality rules

| Code | Rule | Rows rejected |
|---|---|---|
| R01 | End time before start time | 273 |
| R02 | Energy is zero or negative | 273 |
| R03 | Missing required value | 272 |
| R04 | Duplicate SessionID | 272 |
| R05 | Charger does not exist | 272 |

## Tariff (PKR per kWh)

| Charger type | From 1 Dec 2025 | From 1 Jan 2026 |
|---|---|---|
| AC | 50 | 55 |
| DC | 75 | 80 |

## Tools

MySQL 8.0, MySQL Workbench, Python (pandas, numpy), Power BI Desktop, DAX

## Project structure

```
├── Dashboards/          Power BI file (.pbix) and PDF export
├── Dataset/             Clean and dirty CSV files
├── ETL_and_Generator/   Python synthetic data generator
├── SQL Scripts/         Schema, warehouse export, views and queries
├── images/              Dashboard screenshots
└── EV_Charging_Intelligence_Final_Report.pdf
```

## How to run

1. Create the account that owns the stored procedures (use your own password):
   ```sql
   CREATE USER IF NOT EXISTS 'localhost'@'%' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON EVChargingDW.* TO 'localhost'@'%';
   ```
2. In MySQL Workbench, run `SQL Scripts/EVChargingDW_export(1).sql`. It creates the warehouse with its data and procedures.
3. Run `reporting_view.sql`, `availability_view.sql` and `rejects_view.sql`.
4. Run `verification_queries.sql` to check the row counts and `olap_queries.sql` for analysis.
5. Open `Dashboards/EVChargingDashboards.pbix` in Power BI Desktop and point it to your MySQL server.

To build the source database, run `01_create_tables.sql`, then `02c_load_full_inserts.sql`.

To generate the data again:

```bash
pip install pandas numpy
cd ETL_and_Generator
python generate_ev_data.py --out ev_data
```

## Limitations

- Loading sessions into the staging table is currently a manual step.
- There are no customer or vehicle dimensions.
- Reject rate uses a fixed row count in the dashboard.
