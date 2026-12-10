# LAPD Crime Analysis 2020–2024 (Python)

**Cleaning 1M+ police reports from four linked tables into one analysis-ready dataset, then turning it into answers: where crime happens, when, to whom, and how often it ends in arrest.**

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Folium` · `Parquet (PyArrow)` · `Jupyter`

---

## At a glance

| | |
| --- | --- |
| **Data** | LAPD crime reports, 2020–2024: **1,004,894 incidents**, 4 source tables linked on `DR_NO` |
| **Pipeline** | 4 CSVs → key validation → one-to-one merge → cleaning → feature engineering → **1 Parquet file (44 columns)** |
| **Analysis** | 17 questions answered with pandas and seaborn: trends, seasonality, time of day, victims, weapons, arrests |
| **Notebooks** | `01` Cleaning and Parquet build · `02` Analysis and charts |

---

## Key findings

All numbers come from the notebook outputs.

1. **Crime rose then flattened.** Reports grew from 199,847 (2020) to 209,876 (+5.0%) in 2021 and 235,259 (+12.1%) in 2022, then eased to 232,345 (−1.2%) in 2023. 2024 holds only 127,567 records, so I treat it as an incomplete year and do not read it as a decline.
2. **Volume is spread across many areas.** Central District (6.9%), 77th Street (6.1%) and Pacific (5.9%) lead, but the top five areas account for only about 30% of all reports.
3. **Vehicle theft dominates the day.** Stolen vehicles are the most common crime in three of four time blocks (night, afternoon, evening); identity theft leads in the morning. The evening block has the most (48,044 stolen-vehicle reports).
4. **27.0% of reports are violent** (271,803), and the most common recorded weapon is bodily force (174,739 reports, about 17% of all incidents).
5. **Only 9.0% of reports end in an arrest.** The five highest-volume areas (Central, 77th Street, Pacific, Southwest, Hollywood) are *not* in the top five by arrest rate; Harbor (12.7%), Mission (12.5%) and North Hollywood (12.5%) are.
6. **Averages hide late reporting.** Identity theft averages 68.5 days to report while crimes against children (13 or under) average 157 days 
7. **Victim profile.** Average victim age is 40 , based on the 73% of records with a valid age. Minors account 25,566 reports (about 2.5%) of total reports.

> These are descriptive findings, not causal claims. Counts are reports, not rates per population.

---

## What I did

### Notebook 1: Cleaning and building the dataset

1. **Loaded** four semicolon-delimited tables (`CrimeIncidents`, `VictimDetails`, `CrimeDetails`, `CrimeLocation`).
2. **Validated the keys:** every table has 1,004,894 rows with zero duplicate `DR_NO` values.
3. **Merged** with `validate="one_to_one"`, so pandas would fail loudly if a key were duplicated. Row count was verified after the merge (1,004,894 in, 1,004,894 out).
4. **Cleaned** dates, times, ages, sex and coordinates (rules below).
5. **Engineered features:** year, month, weekday, day/night, age group, reporting delay, and flags for violent crime, recorded weapon, minor victim and arrest.
6. **Saved to Parquet** (snappy) and reloaded it to confirm the shape (1,004,894 × 44).

### Notebook 2: Analysis

| Theme | Questions |
| --- | --- |
| Headline KPIs | Total, violent share, minors, arrest rate, top weapon |
| Trends | Year over year change · monthly seasonality · 3-month rolling average |
| Where | Crimes by area · top premises · violent share by area · arrest rate vs volume |
| When | Weekday × hour heatmap · day vs night by area · top crimes by time of day |
| Who | Victim age distribution · age × sex pyramid · crime types by sex |
| How | Weapon-recorded rate by crime type · reporting delay by crime type |

---

## Data quality decisions

| Issue | What I did | Effect |
| --- | --- | --- |
| Invalid victim ages (outside 1–100) | Set to missing, not treated as ages | 269,316 records (26.8%) have no valid age, so age results use the other 73% |
| Impossible hours | `TIME_OCC` is HHMM; hour = `TIME_OCC // 100`, kept only if 0–23 | No invalid hours enter the heatmap |
| Negative reporting delays | Treated as data errors and set to missing | Delay statistics are not distorted |
| Unknown sex values | Anything other than M or F analysed as unknown | Sex charts use M and F only |
| Missing weapon | Read as "not recorded", never as "no weapon" | The metric is a weapon-*recorded* rate |
| Duplicate or orphan reports | Checked and merged with one-to-one validation | No inflated counts |

### Definitions

- **Violent crime:** crime description matches homicide, manslaughter, rape, robbery, assault, battery, kidnapping, lynching, brandishing a weapon, shots fired, human trafficking and sexual offences against persons.
- **Arrest:** case status is `Adult Arrest` or `Juv Arrest`. This is a case status, not a conviction.
- **Weapon recorded:** the weapon description is not blank. It includes bodily force, so several assault types show a near-100% rate.
- **Day:** 06:00–17:59. **Night:** 18:00–05:59.

---

## Known limitations and next steps

- **Hotspot map not yet included.** The source CSV stores coordinates with a decimal comma (for example `34,2124`), which parsed as missing. The fix is to read the file with `decimal=","`; the geographic hotspot grid and Folium heatmap follow from that.
- **2024 is incomplete,** so it is excluded from trend conclusions.
- **Rates need population.** Next step: join area population to report per-capita rates, since raw counts favour larger areas.
- **Possible extensions:** forecasting monthly volume, and a Power BI or Tableau dashboard on the same Parquet file.

---

## Run it yourself

1. Download the data (see below) and place the four CSVs in `data/raw/`.
2. Run `notebooks/01_cleaning_and_parquet.ipynb` to create `data/processed/lapd_crime_master.parquet`.
3. Run `notebooks/02_analysis.ipynb`.

**Data:** LAPD crime reports from the City of Los Angeles Open Data portal (Crime Data from 2020 to Present). Raw and processed data are not committed because of file size.

## Skills demonstrated

| Skill | Where |
| --- | --- |
| Data wrangling at scale (1M+ rows) | Multi-table merge, validation, Parquet |
| Data quality and defensible assumptions | Cleaning rules, definitions, limitations section |
| Exploratory analysis and visualisation | 17 questions, heatmap, pyramid, scatter, rolling average |
| Feature engineering | Time, age, delay and boolean flags |
| Business framing | Findings written as decisions, with caveats |
| SQL ↔ Python consistency | Same questions answered in T-SQL and pandas |

---



