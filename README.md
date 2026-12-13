# Flight Operations Analytics | Microsoft Fabric Data Engineering Project

## Project Overview

An end-to-end Data Engineering and Business Intelligence project built using Microsoft Fabric, PySpark, Delta Lake, Data Pipelines, and Power BI.

The project processes real U.S. airline flight performance data from the Bureau of Transportation Statistics (BTS).

It demonstrates how raw operational data can be ingested, cleaned, validated, transformed, and presented through interactive business dashboards.

### Project Highlights

- Processed 570,266 real flight records.
- Implemented Bronze, Silver, and Gold Medallion Architecture.
- Automated ingestion and transformations using Fabric Data Pipelines.
- Developed PySpark notebooks for data cleaning and aggregation.
- Implemented data quality checks and validation.
- Created three business-ready Gold Delta tables.
- Built a Power BI semantic model and interactive reports.
- Validated the end-to-end pipeline execution.

---

## 1. Business Problem

Airline operations generate large volumes of flight information, including departure times, arrival times, delays, cancellations, and diversions.

Analyzing this information directly from raw files is difficult.

Airline operations teams need reliable information to answer questions such as:

- Which airlines experience higher departure delay rates?
- Which airports handle the highest flight volumes?
- Which airports experience frequent cancellations?
- Which routes experience higher average arrival delays?
- What percentage of flights depart at least 15 minutes late?
- How do cancellation and diversion rates vary across airlines?

### Business Objective

Develop an automated data engineering solution that converts raw flight records into validated, business-ready datasets for operational performance reporting.

---

## 2. Data Source

**Source:** U.S. Department of Transportation, Bureau of Transportation Statistics (BTS)

**Dataset:** Reporting Carrier On-Time Performance

**Period:** September 2026

**Source format:** CSV

**Source file size:** Approximately 119 MB

**Total records:** 570,266

Official data source:

https://www.transtats.bts.gov/

### Data Attributes

The dataset includes:

- Flight date
- Airline code
- Flight number
- Origin and destination airports
- Scheduled and actual departure times
- Scheduled and actual arrival times
- Departure and arrival delays
- Cancellation and diversion indicators
- Flight distance
- Delay causes

The complete source dataset is not stored in this repository.

---

## 3. Technologies Used

| Technology | Purpose |
|------------|---------|
| Microsoft Fabric | Unified analytics platform |
| Fabric Data Factory | Data ingestion and orchestration |
| Copy Data Activity | CSV ingestion into Bronze |
| Fabric Lakehouse | Delta table storage |
| Apache Spark / PySpark | Data transformations |
| Delta Lake | Persistent Bronze, Silver, and Gold tables |
| SQL Analytics Endpoint | SQL-based data validation |
| Power BI | Business reporting and visualization |
| DAX | Dynamic business KPI calculations |
| GitHub | Source code and project documentation |

---

## 4. Solution Architecture

The project follows the Medallion Architecture.

```text
U.S. BTS Flight Dataset
          |
          v
Raw CSV File
          |
          v
Microsoft Fabric Lakehouse
Files/Raw
          |
          v
Fabric Data Pipeline
Copy Data Activity
          |
          v
BRONZE LAYER
dbo.Bronze_FlightOperations
570,266 records
          |
          v
PySpark Silver Transformation
          |
          v
SILVER LAYER
silver.FlightOperations
570,266 records
          |
          v
PySpark Gold Transformation
          |
          +-------------------------+
          |                         |
          v                         v
gold.AirlinePerformance     gold.AirportPerformance
12 records                  353 records
          |
          +-------------------------+
          |
          v
gold.RoutePerformance
5,786 records
          |
          v
Power BI Semantic Model
SM_FlightOps_Analytics
          |
          v
Power BI Report
RPT_FlightOps_Analytics
```

All three Gold tables are independently derived from the Silver layer.

---

## 5. Bronze Layer: Data Ingestion

### Objective

Preserve raw source records for downstream processing.

### Implementation

A Microsoft Fabric Data Pipeline uses the Copy Data activity to ingest the BTS CSV file into the Lakehouse.

**Source:**

`Files/Raw/Flight Operations.csv`

**Destination:**

`dbo.Bronze_FlightOperations`

**Load strategy:** Full refresh using Overwrite.

### Result

570,266 flight records successfully ingested into the Bronze Delta table.

---

## 6. Silver Layer: Data Cleaning and Transformation

### Objective

Convert raw flight records into clean, validated, and consistently structured data.

### Transformations Implemented

#### Data Type Conversion

Converted source string columns into appropriate data types:

- Year, Month, and Day: Integer
- FlightDate: Date
- Delay and distance measurements: Double
- Cancellation and diversion flags: Integer

#### Column Name Standardization

Converted technical source column names into business-readable PascalCase names.

Examples:

| Bronze Column | Silver Column |
|---------------|---------------|
| FL_DATE | FlightDate |
| OP_UNIQUE_CARRIER | AirlineCode |
| ORIGIN | OriginAirport |
| DEST | DestinationAirport |
| DEP_DELAY | DepartureDelay |
| ARR_DELAY | ArrivalDelay |
| CANCELLED | CancelledFlag |
| DIVERTED | DivertedFlag |

#### String Standardization

Applied PySpark trimming to String columns to remove unnecessary leading and trailing spaces.

#### Null Handling

Investigated missing values based on business meaning.

For example:

- Cancelled flights may not have arrival delay information.
- Diverted flights may have unavailable arrival metrics.
- Cancellation codes are generally absent for non-cancelled flights.

Legitimate null values were preserved rather than blindly replaced with zero.

#### Duplicate Validation

Performed exact duplicate checks.

**Duplicate records detected: 0**

#### Automated Data Quality Checks

The production Silver notebook validates:

- Non-empty datasets
- Critical identifier fields
- Exact duplicate records

Validation failures raise exceptions to prevent invalid data from progressing downstream.

### Silver Output

**Table:** `silver.FlightOperations`

**Records:** 570,266

---

## 7. Gold Layer: Business Aggregations

The Gold layer converts cleaned flight records into business-ready performance metrics.

### Gold Table 1: Airline Performance

**Table:** `gold.AirlinePerformance`

**Records:** 12

Metrics include:

- Total flights
- Average departure delay
- Average arrival delay
- Cancelled flights
- Diverted flights
- Cancellation rate
- Diversion rate
- Departure delay 15+ minute rate
- Arrival delay 15+ minute rate

### Gold Table 2: Airport Performance

**Table:** `gold.AirportPerformance`

**Records:** 353

Metrics include:

- Total departing flights
- Average departure delay
- Cancelled flights
- Diverted flights
- Cancellation rate
- Diversion rate
- Departure delay 15+ minute rate

### Gold Table 3: Route Performance

**Table:** `gold.RoutePerformance`

**Records:** 5,786

Metrics include:

- Origin airport
- Destination airport
- Directional route label
- Total flights
- Average departure delay
- Average arrival delay
- Cancellation rate
- Diversion rate
- Departure delay 15+ minute rate
- Arrival delay 15+ minute rate

Routes are directional.

For example, JFK to LAX and LAX to JFK are treated as separate routes.

---

## 8. Pipeline Orchestration

**Pipeline:** `PL_FlightOps_Ingestion`

The pipeline executes three activities sequentially:

1. Copy BTS flight data into Bronze.
2. Execute Silver transformation notebook.
3. Execute Gold transformation notebook.

### Orchestration Features

- Success-based activity dependencies
- Notebook execution
- Retry configuration
- Data quality validation
- Pipeline monitoring
- Full-refresh processing

### Execution Result

The end-to-end pipeline completed successfully.

The Gold Notebook activity succeeded after a retry during the validated pipeline execution

## Power BI Dashboards

The Power BI report provides insights into airline delays,cancellations, airport operations, and route performance.

### Airline Performance
![Airline Performance](screenshots/Airline%20Performance.png)

### Airport Performance
![Airport Performance](screenshots/Airport%20Performance.png)

### Route Performance
![Route Performance](screenshots/Route%20Performance.png)
