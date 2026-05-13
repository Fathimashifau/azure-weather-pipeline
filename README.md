# Real-Time Weather Data Pipeline

## Overview
An end-to-end data engineering pipeline that fetches real-time 
weather data for Kerala using Open-Meteo API, processes it through 
Medallion Architecture and visualizes it in Power BI.

## Architecture
External API → Azure Data Factory → Azure Blob Storage → 
Azure Databricks (Bronze → Silver → Gold) → Power BI

## Technologies Used
- Python, PySpark
- Azure Data Factory (ADF)
- Azure Databricks
- Azure Blob Storage
- Delta Lake
- Power BI

## Pipeline Layers
- **Bronze:** Raw data ingestion from Open-Meteo API
- **Silver:** Data cleaning and transformation using PySpark
- **Gold:** Final aggregated data for visualization

## Dashboard
Interactive Kerala Weather Dashboard showing temperature, 
windspeed and weather conditions
