# UK Airport Delay Research

This repository contains a Tableau-based research project on UK airport punctuality trends, focusing on delay behavior by airline, airport, month, and flight type.

## Project Goal

Analyse UK airport flight punctuality data to support research and decision-making across:
- airport operations
- airline performance monitoring
- policy/regulatory oversight
- passenger reliability insights

The project combines:
1. data preparation in Tableau Prep
2. dimensional modelling (star schema)
3. OLAP design thinking
4. visual analytics in Tableau

## Repository Contents

- `dm1.twb` — Tableau workbook containing the analytical model and visualisations.
- `Sheet 1.png` to `Sheet 4.png` — exported worksheet snapshots.
- `UK Airport delays IATA dataset.docx` — report write-up and methodology narrative.
- `UK Airport delays IATA dataset prof.pdf` — report output version.
- `README.md` — this documentation.

## Data Scope and Grain

Based on the workbook and report, the analysis uses monthly punctuality records and models data at approximately:

**one row per reporting period × reporting airport × airline × flight type (and route context in warehouse design).**

Core analytical fields present in the workbook include:
- `Report_Year`
- `Report_Month`
- `airport_name`
- `airline_name`
- `scheduled_charter`
- `number_flights_matched`
- `average_delay_mins`

## Data Preparation Summary (Tableau Prep)

The report documents the following preparation tasks:
- union monthly source files into a single pipeline
- remove duplicate rows
- trim leading/trailing whitespace
- standardise airline naming/capitalisation
- map/replace airport codes with full airport names (using airport reference data)
- standardise `scheduled_charter` labels to a consistent target scheme: `Scheduled` or `Charter` (for example, unify variants such as `schedule` and `S` into `Scheduled`)

## Analytical Data Model

The documented warehouse design follows a **star schema** pattern:

### Fact Table
- `Fact_Punctuality`
  - keys: `date_id`, `airport_id`, `airline_id`, `route_id`, `flight_type_id`
  - measures include:
    - `number_flights_matched`
    - `number_flights_cancelled`
    - `average_delay_mins`
    - late-flight percentage buckets

### Dimension Tables
- `Dim_Date`
- `Dim_Airport`
- `Dim_Airline`
- `Dim_Route`
- `Dim_Flight_Type`

Design rationale highlighted in the report:
- OLAP-friendly separation of facts vs dimensions
- surrogate integer keys for faster joins and cleaner integration
- explicit separation of reporting airport and destination route context

## OLAP Design Summary

The report describes an OLAP cube using `Fact_Punctuality` with dimensions and hierarchies such as:
- **Time:** Year → Month
- **Destination:** Country → City
- **Reporting Airport:** Country → Airport
- **Airline:** Airline Name
- **Flight Type:** Scheduled/Charter

Example OLAP operations discussed:
- drill-down (year to month)
- roll-up (city to country)
- slice (single airline focus)

## Tableau Workbook (`dm1.twb`)

The workbook contains four worksheets (named `Sheet 1`–`Sheet 4`) and uses a parameter-driven KPI threshold approach.

### Workbook Data Sources
The workbook references CSV-based tables:
- `Fact_Punctuality.csv`
- `Dim_Airline.csv`
- `Dim_Airport.csv`
- `Dim_FlightType.csv`

> Note: The workbook currently stores original local Windows file path references in connection metadata. If the source CSV files are not present locally, you must repoint data connections in Tableau.

### Calculated / Interactive Logic
- Parameter: **Target Delay Parameter** (`Parameter 1`)
  - default: `25`
  - range: `0` to `60` (step `5`)
- Calculated field: **KPI Color Code**
  - compares `AVG(average_delay_mins)` against the delay target
  - outputs `Met Target` or `Missed Target`

## Visualisations (Project Deliverables)

The report describes four key visualisations:

1. **Parameter-driven KPI chart**
   - compares airline delay performance against a dynamic threshold.
2. **Dual-axis time series**
   - overlays flight volume and average delays over time.
3. **Seasonal heatmap**
   - highlights monthly/seasonal delay hotspots by carrier.
4. **Flight type scatter plot**
   - explores relationship between flight volume and delay severity, segmented by scheduled vs charter.

Associated screenshots are available as `Sheet 1.png` to `Sheet 4.png`.

### Current Worksheet Name Mapping

Until worksheet names are renamed in Tableau, use this mapping:

| Workbook sheet name | Visualisation type |
| --- | --- |
| `Sheet 1` | Parameter-driven KPI chart |
| `Sheet 2` | Dual-axis time series |
| `Sheet 3` | Seasonal heatmap |
| `Sheet 4` | Flight type scatter plot |

## How to Use This Repository

### View Documentation and Outputs
- Read this `README.md`.
- Review the report in `UK Airport delays IATA dataset.docx` (or PDF version).
- Check the worksheet images for quick visual references.

### Open and Explore the Tableau Workbook
1. Open `dm1.twb` in Tableau Desktop.
2. If prompted, repoint data connections to local copies of required CSV files.
3. Validate field mappings and data types.
4. Interact with filters and the delay parameter to reproduce insights.

## Known Limitations

- Raw CSV source files are not currently included in this repository snapshot.
- Workbook sheet names are generic (`Sheet 1` etc.), which reduces discoverability.
- Connection metadata includes machine-specific file paths from the original author environment.

## Suggested Improvements

- Add source CSV datasets (or a sample subset) with a clear data dictionary.
- Rename worksheets from generic names to semantic business titles.
- Include SQL DDL scripts used for star schema implementation.
- Add a reproducible data-refresh workflow (Tableau Prep flow + load script).
- Add a simple architecture diagram (prep → warehouse → OLAP → Tableau).

## Research Value

This project demonstrates a practical analytics pipeline from data cleaning to BI reporting, with useful patterns for:
- operational performance monitoring
- seasonal bottleneck identification
- carrier-level punctuality benchmarking
- decision support for airport and airline planning
