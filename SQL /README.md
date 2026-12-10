# LAPD Crime Analysis 2020–2024 | SQL Server

**An end-to-end SQL project: auditing, cleaning and consolidating four raw LAPD crime tables, then answering 25+ business questions about where, when, how and to whom crime happens in Los Angeles.**

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Cleaning%20%26%20EDA-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Project Overview

Public safety teams and police need trustworthy numbers before they can allocate resources, plan prevention programmes or report trends. Raw crime data rarely comes in that shape. This project takes LAPD crime records for 2020–2024, split across four excel tables, and turns them into a single, validated, analysis-ready dataset, then mines it for insight and possible solutions.

The work is split into two scripts:

| # | Script | Purpose |
|---|--------|---------|
| 1 | [`01_Data_Cleaning_and_Validation`](./01_data_cleaning_and_validation.sql) | Profile, validate and consolidate the raw tables into one view |
| 2 | [`02_LAPD_Crime_Analysis_2020_2024 Data Analysis on SQL`](./02_crime_analysis_queries.sql) | KPIs and exploratory analysis across areas, time, victims, weapons and geography |

---

## Business Questions Answered

- Which LAPD areas record the most crime, and what are the dominant crime types in each?
- How has crime changed year over year, month by month, and by day of week and hour?
- Is crime concentrated at night? Which areas have the most night-time incidents?
- Who are the victims, by age, sex and descent, and which crimes involve minors?
- Which weapons and premises appear most often?
- Which areas have the highest arrest rates?
- Where are the geographic and street-level hotspots?
- Which crime categories take longest to be reported?

---

## What the data shows

These figures come from the project's Power BI and Python builds of the same dataset. The queries in this repository answer the same questions, so you can reproduce them by running the script.

- **Scale:** 1,004,894 reports. Volume rose from 199,847 (2020) to 235,259 (2022), then 232,345 (2023). 2024 holds only 127,567 records because the extract is incomplete.
- **Where:** Central Precint (about 70K), 77th Street (62K) and Pacific (60K) record the most crime, but the top five districts account for only about 30% of reports.
- **What:** stolen vehicles are the most common crime (about 115K), followed by simple battery and burglary from vehicles.
- **Outcomes:** about 9% of reports end in an arrest, and the busiest area (Central) has one of the lowest arrest rates.
- **Reporting:** identity theft averages 68 days to report against a median of 7, which is why the queries compare mean and median delays.

## Tech Stack

- **Database:** Microsoft SQL Server (T-SQL)
- **Techniques:** CTEs, window functions, multi-table joins, views, conditional aggregation, date/time functions, data-quality checks
- **Dataset:** LAPD crime incident data, 2020–2024, normalised across four tables:

| Table | Contents |
|-------|----------|
| `CrimeIncidents` | Report number (`DR_NO`), dates, time, crime codes and descriptions |
| `VictimDetails` | Victim age, sex and descent |
| `CrimeDetails` | MO codes, premises, weapon, case status |
| `CrimeLocation` | Area, reporting district, street, cross street, lat/lon |

All tables join on `DR_NO`.

---

## Script 1: Data Cleaning & Validation

Before any analysis, I check whether the data can be trusted.

1. **Data profiling:** schema inspection via `INFORMATION_SCHEMA` and row counts per table.
2. **Consolidation:** a `CrimeAnalysis` view that `LEFT JOIN`s all four tables onto the incident table, so no incident is lost and every downstream query reads from one source.
3. **Referential integrity:** counts incidents with no matching victim, crime-detail or location record.
4. **Null and blank audit:** missing dates, crime descriptions, victim age and sex, weapon codes and coordinates.
5. **Weapon completeness matrix:** classifies records as code and description both present, one missing, or both missing.
6. **Placeholder detection:** finds non-standard victim sex values (`X`, `H`, `-`) and negative ages.
7. **Standardisation:** maps victim sex to `M` / `F` / `Other/Unverified` / `Missing`.
8. **Logical and range checks:** flags reports dated before the offence, implausible ages (below 0 or above 110), invalid times (such as minutes of 60 or more), placeholder `0,0` coordinates and points outside the Los Angeles bounding box.

**Why it matters:** analysis on unvalidated data produces confident but wrong answers. This script documents what is wrong with the data and how it is handled.

---

## Script 2: Crime Analysis

Queries are grouped into six sections, all running on the `CrimeAnalysis` view.

| Section | Focus | Example outputs |
|---------|-------|-----------------|
| **A. KPIs** | Headline metrics in one row | Total crimes, serious-violent and violent counts and %, minor victims, child-related crimes, most common weapon |
| **B. Areas & crime types** | Where and what | Crimes per area with % share, top 5 crime types per area, top and bottom 10 crimes overall |
| **C. Trends over time** | When | Yearly totals, YoY % change, monthly patterns, busiest weekday and hour, day vs night split, night-time crime by area, average reporting delay |
| **D. Victims** | Who | Victims by age band and sex, crimes affecting each gender most, victims by descent, crimes involving minors |
| **E. Weapons, premises & outcomes** | How and with what result | Top 10 weapons, top premises, arrest rate by area |
| **F. Geospatial** | Hotspots | Top street locations, lat/lon density grid with top crime per cell, area → crime type → outcome flow, crime category breakdown |

### Design decisions worth noting

- **Tiered violent-crime definition.** Rather than one broad filter, crimes are flagged as *serious violent* (homicide, rape, robbery, aggravated assault) and *violent* (a wider set including battery, kidnapping and weapon offences), so readers can choose the stricter or broader view.
- **Child-related crimes** are captured by crime type as well as victim age, so cases with a missing age are not silently dropped.
- **Defensive filters:** invalid times, placeholder coordinates and `UNKNOWN`/blank values are excluded where they would distort results.
- **Ordered CASE logic:** in the crime category breakdown, specific rules (fraud, sexual offences) are evaluated before broad `LIKE` patterns so that records land in the right bucket.
- **Reporting-delay averages** only include groups with over 1,000 records, which avoids noise from rare crime types.

---

## Skills Demonstrated

| Area | Evidence |
|------|----------|
| **Data quality** | Profiling, null audits, placeholder detection,duplicate detection, range and logic validation |
|**Database design** |	Relational database design, table relationships, primary and foreign keys, database diagrams, normalization
| **Data modelling** | Multi-table consolidation into a reusable view |
| **CTEs** (`WITH`) | Year-over-year change, day vs night, age bands, top-N per group |
| **Advanced SQL** | CTEs, `ROW_NUMBER`, `RANK`, `LAG`, `SUM() OVER`, conditional aggregation |
| **Analytical thinking** | Defining KPIs, tiered classifications, normalising to percentages and rates |
| **Domain framing**| Translating public-safety questions into useful queries |
| **Documentation** | Sectioned, commented scripts with a clear purpose for each query |
| **Spatial bucketing** | `ROUND(LAT, 2), ROUND(LON, 2)` grid (about 1 km cells) to find hotspots without GIS tools |

---

## How to Run

1. Create a SQL Server database named `LAPD_Crime_Analysis_2020_2024`.
2. Load the four source tables (`CrimeIncidents`, `VictimDetails`, `CrimeDetails`, `CrimeLocation`) into the `dbo` schema.
3. Run `01_data_cleaning_and_validation.sql` to profile the data and create the `CrimeAnalysis` view.
4. Run `02_crime_analysis_queries.sql` section by section to reproduce the analysis.

**Requirements:** SQL Server 2017+ (uses `TRIM`, `CREATE OR ALTER`) and SSMS or Azure Data Studio.

## Business rules and definitions

| Rules | Definition |
| --- | --- |
| **Violent (all)** | Homicide, manslaughter, rape, robbery, assault, battery, kidnapping, lynching, brandishing, shots fired, human trafficking and sexual offences against persons |
| **Violent (serious)** | Homicide, rape, robbery and aggravated assault |
| **Child-related** | Victim aged 1–17, or a child-specific offence type (for example child abuse, offences against children, drugs to a minor) |
| **Valid victim age** | 1–100; anything else is treated as missing |
| **Hour of day** | `TIME_OCC / 100`, with times above 2359 or with minutes of 60 or more excluded |
| **Day / night** | Day 06:00–17:59, night 18:00–05:59 |
| **Arrest** | Case status is `Adult Arrest` or `Juv Arrest`; this is a status, not a conviction |
| **Weapon recorded** | Weapon description is not blank. A blank means *not recorded*, not *no weapon* |
| **Coordinates** | `LAT` and `LON` of 0 are placeholders and are excluded |

---

## Possible Next Steps

- Build a Power BI or Tableau dashboard on top of the `CrimeAnalysis` view
- Add population data to calculate crime rates per 100,000 residents
- Persist cleaned fields (for example standardised victim sex) into the view
- Add a time-series forecast of monthly incidents

---

## About the Author

**Keith K Ndebele**

Data analyst with a focus on SQL, data cleaning and exploratory analysis.

