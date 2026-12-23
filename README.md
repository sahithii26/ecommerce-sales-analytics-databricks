
# E-Commerce Sales Analytics using Databricks

## Project Overview

This project demonstrates an end-to-end data engineering
pipeline for E-Commerce Sales Analytics using Databricks,
PySpark, Spark SQL, Delta Lake and Unity Catalog.

The project implements Medallion Architecture to transform
raw sales data into meaningful business insights through
Bronze, Silver and Gold layers.

## Technologies Used

- Databricks
- Python
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Databricks Dashboards
- GitHub

## Project Architecture

Raw Sales Data
       |
       v
Bronze Layer - Raw Data Ingestion
       |
       v
Silver Layer - Data Cleaning and Validation
       |
       v
Gold Layer - Business Aggregations
       |
       v
E-Commerce Sales Analytics Dashboard

## Medallion Architecture

### Bronze Layer

Stores raw sales data for further processing.

Table:
- workspace.bronze.sales_raw

### Silver Layer

Performs data cleaning, transformation and validation.
Separates cleaned and rejected records.

Tables:
- workspace.silver.sales_cleaned
- workspace.silver.sales_rejected

### Gold Layer

Creates business-ready aggregated tables for reporting
and dashboard visualization.

Tables:
- workspace.gold.category_sales
- workspace.gold.daily_sales
- workspace.gold.product_sales
- workspace.gold.sales_kpis

## Key Performance Indicators

| Metric | Result |
|--------|--------|
| Total Revenue | INR 317,500 |
| Total Orders | 7 |
| Units Sold | 18 |
| Average Order Value | INR 45,357.14 |

## Dashboard

The Databricks dashboard provides insights into:

- Total revenue
- Total orders
- Units sold
- Average order value
- Product-wise sales
- Category-wise revenue

## Repository Files

- project.ipynb - Databricks project notebook
- ecommerce_sales_dashboard.lvdash.json - Dashboard definition
- README.md - Project documentation

## How to Execute

1. Create or open a Databricks workspace.
2. Import the project.ipynb notebook.
3. Configure the required catalog and schemas.
4. Provide the required source data.
5. Execute the notebook cells in sequence.
6. Verify the Bronze, Silver and Gold tables.
7. Import the dashboard JSON file.
8. Configure the dashboard data sources and SQL warehouse.

## Learning Outcomes

- Data ingestion using Databricks
- Data transformation using PySpark
- Data cleaning and validation
- Spark SQL aggregations
- Delta Lake table management
- Unity Catalog organization
- Medallion Architecture implementation
- Business KPI dashboard development
- GitHub version control

## Future Enhancements

- Automated data pipelines using Databricks Jobs
- Incremental data processing
- Real-time streaming using Spark Structured Streaming
- Azure cloud storage integration
- Automated data quality checks
- CI/CD integration
- ## Dashboard Preview

![E-Commerce Sales Analytics Dashboard](dashboard.png)

## Author

Sahithi Thaduri

B.Tech - Computer Science and Engineering

Aspiring Data Engineer
