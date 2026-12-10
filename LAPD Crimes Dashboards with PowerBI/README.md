# Los Angeles Crime Analysis | Power BI Dashboard (2020–2024)

An interactive, five-page Power BI report analysing **1,004,894 recorded LAPD crime incidents** from 2020 to 2024. The project explores crime trends, when and where incidents occur, victim demographics, recorded weapons and case-status outcomes.

The objective was to transform multiple crime datasets into an interactive analytical report that makes complex patterns easier to explore, understand and communicate to the public and stakeholders at large.

**Technologies:** `Power BI` · `DAX` · `Power Query` · `Data Modelling` · `Data Cleaning` · `Data Visualisation` · `Data Storytelling` . `Table Relationships`.

---

## Project Overview

| Category | Details |
|---|---|
| **Dataset** | 1,004,894 LAPD crime incidents, 2020–2024 |
| **Data sources** | Four linked tables: Crime Incidents, Victim Details, Crime Details and Crime Locations |
| **Data model** | Relational model using `DR_NO` as the incident identifier |
| **Report pages** | 5 interactive dashboards |
| **Interactivity** | Year, Crime Type and LAPD Area slicers |
| **Visualisations** | KPI cards, bar charts, line charts, donut charts, heatmaps, maps and stacked charts |
| **Primary objective** | Identify crime patterns, geographical concentrations and recorded case-status trends |

---

## Dashboard Pages and Key Findings

### 1. Executive Overview

Provides a high-level view of recorded crime incidents, crime classifications and victim demographics.

**Key findings:**

- Recorded incidents increased from approximately **200K in 2020** to a peak of **235K in 2022**, before remaining relatively stable at **232K in 2023**.
- The 2024 extract contains approximately **128K incidents** and is incomplete, so it should not be interpreted as evidence of a substantial annual decline.
- Stolen vehicles were the most frequently recorded offence, with approximately **115K incidents (11% of the dataset)**.
- Simple battery, burglary from vehicles and identity theft were also among the most common recorded offences.
- The average recorded victim age was approximately **40 years**.

### 2. Crime Patterns and Trends

Examines how recorded incidents vary by weekday, month, hour and time of day.

**Key findings:**

- Friday recorded the highest weekday total at approximately **154K incidents**, while Tuesday had the lowest at **138K**.
- Crime occurrence counts generally increased throughout the day, with elevated activity during the afternoon and evening.
- The lowest hourly count occurred around **5 AM**, with approximately 17K incidents.
- At 1 AM on Sunday, approximately **5,829 incidents** were recorded, compared with **3,551 on Tuesday**.
- A noticeable spike at noon, with approximately **68K incidents**, suggests that some occurrence times may have been approximated or recorded at 12:00. This pattern requires cautious interpretation.

### 3. Geographic Crime Analysis

Explores the geographical distribution of incidents and compares crime patterns across LAPD areas.

**Key findings:**

- Central recorded approximately **70K incidents**, making it the busiest LAPD area in the analysis.
- Other high-volume areas included 77th Street (62K), Pacific (60K), Southwest (57K) and Hollywood (52K).
- A high incident count does not necessarily indicate a higher proportion of violent crime.
- Among the ten busiest areas, the analyst-defined violent-crime share ranged from approximately **19% in Pacific** to **43% in 77th Street and Southeast**.
- Pacific illustrates this distinction: it ranked among the busiest areas but had the lowest violent-crime share among the ten.

### 4. Victim Demographics

Examines recorded victim age groups, sex and descent categories.

**Key findings:**

- Victim records aged **25–34** formed the largest age group, with approximately **205K records**.
- Victim records aged 25–44 represented approximately half of records with a known age.
- Approximately **26K victim records involved individuals under 18**.
- Approximately **269K records (27%) had no recorded victim age**, highlighting an important data-quality limitation.
- Recorded victim sex categories were approximately 45% male, 40% female and 16% unknown or unspecified. Percentages may not total exactly 100% because of rounding.

### 5. Case Status, Weapons and Arrests

Explores recorded case-status categories, weapon descriptions and differences in recorded arrest status across LAPD areas.

**Key findings:**

- Approximately **90K incidents** had an Adult Arrest or Juvenile Arrest status classification.
- Approximately **803K incidents** were recorded as Investigation Continuing.
- Hands, fists and bodily force were the most frequently recorded weapon description, appearing in approximately **175K incidents**.
- Other frequently recorded descriptions included unknown or other weapons, verbal threats and handguns.
- Recorded arrest-status share varied by LAPD area, from approximately **12.7% in Harbor** to **6% in Central**.
- Central had the highest incident volume among the areas examined but the lowest recorded arrest-status share.

**Important interpretation:** Arrest classifications represent recorded administrative case statuses, not convictions or proof of guilt. The arrest-share measure excludes blank and `UNK` status records from its denominator.

---

## Technical Implementation

### Data preparation and modelling

The original dataset was organised into four related tables:

1. **CrimeIncidents:** incident identifiers, occurrence dates, report dates and occurrence times.
2. **VictimDetails:** recorded victim age, sex and descent.
3. **CrimeDetails:** offence descriptions, crime classifications, weapon descriptions and case statuses.
4. **CrimeLocations:** LAPD area names and geographical coordinates.

The tables were connected using `DR_NO`, providing a structured model for analysing incident, victim, offence and location information.

### Data cleaning and transformation

Key preparation activities included:

- Converting occurrence and report dates into appropriate date formats.
- Creating analytical fields for year, month, weekday, hour and time of day.
- Handling invalid victim ages and preserving missing values as unknown.
- Cleaning and standardising victim sex and descent categories.
- Replacing invalid zero geographical coordinates with missing values.
- Creating an analyst-defined violent and non-violent crime classification.
- Creating measures that distinguish incident counts from victim records.

### DAX and analytical measures

Measures were developed to support interactive analysis, including:

- Total recorded incidents.
- Violent and non-violent incidents.
- Crime classification percentages.
- Victim records and average victim age.
- Recorded arrest-status incidents.
- Recorded arrest-status share.
- Weapon and case-status counts.

Incident totals were calculated using distinct incident identifiers to avoid counting the same incident multiple times.

### Dashboard design and interactivity

The five report pages use a consistent visual layout and colour scheme.

- **Red:** analyst-defined violent crime.
- **Blue:** analyst-defined non-violent crime.
- **Green:** primary dashboard theme and highlights.
- **Amber:** selected warning and unknown-status indicators.

Year, Crime Type and LAPD Area slicers allow users to explore the findings from different perspectives across the report.

---

## Skills Demonstrated

| Skill | Application |
|---|---|
| Power BI | Designed and developed a five-page interactive report |
| Power Query | Cleaned, transformed and prepared multiple datasets |
| Data Modelling | Connected four related tables using incident identifiers |
| DAX | Developed calculated measures and analytical KPIs |
| Data Visualisation | Selected charts based on the analytical questions |
| Exploratory Analysis | Investigated temporal, geographical and demographic patterns |
| Data Storytelling | Converted analytical findings into clear, understandable insights |
| Data Quality | Identified missing values, incomplete coverage and recording limitations |

---

## Definitions and Analytical Considerations

- **Violent and non-violent crime:** Analyst-defined categories derived from recorded crime descriptions. These are not presented as official LAPD classifications.
- **Recorded arrest-status share:** Adult Arrest and Juvenile Arrest incidents divided by incidents with known status, excluding blank and `UNK` records.
- **Recorded weapon description:** Indicates that a weapon description is populated. It does not necessarily mean a firearm or physical object was involved; bodily force is also recorded.
- **Victim age:** Ages outside the valid range of 1–100 were treated as missing.
- **Victim records:** Demographic charts describe victim records, not necessarily unique crime incidents.

## Limitations

- **Incomplete 2024 coverage:** The 2024 extract is not a complete annual observation and should be treated separately in year-on-year comparisons.
- **Recorded incidents, not crime rates:** The analysis uses incident counts rather than population-adjusted rates. Population data would be needed for meaningful per-capita comparisons.
- **Missing demographic information:** A substantial number of records have no recorded victim age or other demographic information.
- **Occurrence-time accuracy:** The noon concentration suggests that some recorded occurrence times may be approximate.
- **Recorded case statuses:** Arrest classifications are not convictions, and other case-status categories should not automatically be interpreted as solved or unsolved cases.
- **Descriptive analysis:** The findings identify patterns and associations; they do not establish causation.

---

## Access the Dashboard

1. Download `LAPD_Crime_Analysis_2020_2024.pbix` from this repository.
2. Open the file using **Power BI Desktop**.
3. If prompted, update the data-source paths to the location of your local dataset.
4. Navigate through the five report pages and use the Year, Crime Type and LAPD Area slicers to explore the analysis.


