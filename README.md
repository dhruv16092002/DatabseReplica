# Scalable Data Warehouse Architecture (MariaDB Replication)

This repository showcases a complete end-to-end data warehouse architecture built using MariaDB with Master–Replica replication. The goal is to provide a scalable, production-style environment for analytical workloads, ETL pipelines, and BI dashboards.

![Data Warehouse Architecture](./architecture/architecture.png)


## Overview
The architecture includes:
- A structured Data Warehouse built on MariaDB ColumnStore  
- A Primary (Master) database for all write operations  
- Multiple Read Replicas for scalable, high-performance analytics  
- Full containerization using Docker for quick setup and isolation  

This setup allows the data warehouse to handle increasing reporting workloads while keeping write operations stable and unaffected.

## ETL Integration
The system is designed to integrate seamlessly with modern ETL tools:
- Azure Data Factory  
- Apache Airflow  
- Databricks  
- Microsoft Fabric  

These tools can be used for ingestion, transformation, and loading pipelines across multiple data sources such as S3, SAP, SQL databases, MinIO, and web scrapers.

## Analytics Layer
The replicated database design supports heavy BI workloads from:
- Power BI  
- Tableau  
- Grafana  
- Custom dashboards / Python scripts  

Replicas ensure fast querying without impacting transactional operations.

## Use Cases
- Learning and practicing replication setups  
- Building scalable ETL → DWH → Analytics pipelines  
- Testing BI dashboards with real read-replica scaling  
- Data engineering and architectural experimentation  

## Why This Architecture?
- Scalable read performance  
- Clean separation of write vs. analytical workloads  
- Easy containerized deployment  
- Suitable for both learning and prototype production use  

Feel free to use, modify, or extend this architecture for your own data engineering projects.
