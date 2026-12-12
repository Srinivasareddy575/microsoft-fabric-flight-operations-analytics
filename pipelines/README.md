# Fabric Data Pipeline

## Pipeline Name

PL_FlightOps_Ingestion

## Purpose

Automates the end-to-end Flight Operations data engineering workflow using Microsoft Fabric.

## Pipeline Activities

1. **Copy Data:** Ingests the BTS flight CSV into the Bronze Delta table.
2. **Silver Transformation:** Cleans, standardizes, and validates flight records using PySpark.
3. **Gold Transformation:** Generates airline, airport, and route performance tables.

## Execution Flow

Copy Data → Silver Transformation → Gold Transformation

## Orchestration

- Activities execute sequentially using Success dependencies.
- Notebook activities support retries for transient failures.
- Silver data quality checks prevent downstream processing when validation fails.

## Pipeline Configuration

The JSON file in this folder contains a sanitized version of the Fabric pipeline definition.

Environment-specific identifiers have been replaced with placeholders.
