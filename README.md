# LAPD Crime Analysis (2020–2024) | SQL, Python & Machine Learning

## Project Overview

This project analyzes Los Angeles Police Department (LAPD) crime data from 2020 to 2024 using SQL, Python, data analysis, visualization, and machine learning. The goal is to clean and validate crime records, uncover patterns in reported incidents, and examine trends over time to generate data-driven insights that can help the public, support informed decision-making, and contribute to the development of more effective, evidence-based policing strategies for the future.

The SQL workflow consolidates four tables  `CrimeIncidents`, `VictimDetails`, `CrimeDetails`, and `CrimeLocation`  into a unified `CrimeAnalysis` view for further analysis.

Machine learning will extend the project by exploring whether historical crime data can support forecasting and crime-category classification. Any models will be evaluated carefully, with attention to data quality, bias, and the limitations of historical records.

## Project Objectives

- Clean and validate crime data using SQL.
- Consolidate multiple tables into an analysis-ready view.
- Identify missing values, duplicate records, inconsistent fields, and invalid coordinates.
- Analyze crime trends by year, month, time, category, and geographic area.
- Use Python for exploratory data analysis and visualization.
- Apply machine learning techniques to investigate patterns and evaluate predictive models.
- Present findings through clear visualizations and actionable insights.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft SQL Server | Data profiling, cleaning, validation, joins, and querying |
| Python | Exploratory data analysis and machine learning |
| Pandas & NumPy | Data manipulation and numerical analysis |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Machine learning and model evaluation |
| Power BI / Tableau | Interactive dashboards and reporting |
| Jupyter Notebook | Documenting analysis and experiments |
| Git & GitHub | Version control and portfolio documentation |

## Dataset & Data Structure

The project works with four source tables:

- **CrimeIncidents:** Incident identifiers, reporting and occurrence dates, crime codes, and descriptions.
- **VictimDetails:** Available victim-related attributes, including age, sex, and descent.
- **CrimeDetails:** Crime-related details, including premises, weapons, and incident status.
- **CrimeLocation:** Reporting area, location descriptions, and geographic coordinates.

The tables are joined using `DR_NO`, the incident identifier.

The analysis covers the 2020–2024 period. Actual record counts, date coverage, and data limitations should be confirmed against the downloaded dataset.

## SQL Data Cleaning & Validation

The SQL workflow includes:

1. **Schema profiling:** Inspect column names, data types, and nullability.
2. **Row-count checks:** Count records in each source table.
3. **Data consolidation:** Join the four tables into the `CrimeAnalysis` view.
4. **Referential integrity:** Identify incidents missing associated victim, crime-detail, or location records.
5. **Missing-value analysis:** Audit important fields, including dates, victim attributes, weapon information, and coordinates.
6. **Categorical analysis:** Examine distributions of victim sex and weapon descriptions.
7. **Standardization:** Create consistent categories for missing or non-standard victim-sex values.
8. **Data-quality checks:** Flag suspicious dates, invalid occurrence times, unusual ages, and questionable geographic coordinates.
9. **Duplicate checks:** Investigate repeated incident identifiers in supporting tables to prevent inflated results.

These steps establish a foundation for reliable downstream analysis. Data-quality flags identify records for review; they do not automatically prove that a record is incorrect.

## Exploratory Data Analysis

The Python analysis will investigate questions such as:

- How did recorded crime incidents change from 2020 to 2024?
- Which crime categories appear most frequently?
- Which LAPD reporting areas have the highest numbers of recorded incidents?
- How do incident counts vary by month, day of the week, and time of day?
- Which crime categories increased or decreased over the study period?
- How much of the dataset contains missing or questionable values?
- What geographic patterns can be explored using available latitude and longitude data?

Potential outputs include annual trend charts, crime-category comparisons, time-based visualizations, geographic maps, and data-quality summaries.

## Machine Learning

Machine learning is a planned extension of the analysis, subject to suitable data and a clearly defined prediction target.

### Potential approaches

**1. Crime-category classification**

Explore whether selected incident attributes can classify recorded crime categories. Evaluate the model using a held-out test set and suitable metrics such as precision, recall, and F1-score.

**2. Crime-trend forecasting**

Aggregate incidents into consistent time periods and investigate whether historical counts can help forecast future recorded incident volumes. Compare forecasts against simple baseline methods.

**3. Clustering and pattern discovery**

Use unsupervised learning to explore similarities between time periods, reporting areas, or aggregated crime patterns where appropriate.

### Model evaluation and responsible use

- Compare models with simple baselines rather than relying on accuracy alone.
- Check for data leakage and use time-aware validation for forecasting.
- Document class imbalance, missing data, and model limitations.
- Avoid treating recorded incident counts as the true rate of crime or as proof of individual criminal behavior.
- Do not use experimental results to label individuals or justify discriminatory policing decisions.

## Visualizations & Deliverables

Planned portfolio outputs include:

- Annual crime trends (2020–2024).
- Crime counts by category and reporting area.
- Monthly and time-of-day patterns.
- Geographic distribution of recorded incidents.
- Data-quality summary.
- Machine learning evaluation results, if models are successfully developed.
- A Power BI or Tableau dashboard presenting key findings.

## Key Skills Demonstrated

- SQL querying, joins, aggregation, and views.
- Data profiling, cleaning, and validation.
- Missing-value and duplicate-record analysis.
- Python-based exploratory data analysis.
- Statistical reasoning and visualization.
- Machine learning experimentation and model evaluation.
- Data storytelling and dashboard development.
- GitHub documentation and reproducible analytical workflows.

## Project Status

**Current focus:** SQL data profiling, consolidation, and data-quality validation.

**Next steps:** Complete exploratory data analysis in Python, create visualizations, develop and evaluate suitable machine learning experiments, and publish the final findings.

## Data Source & Limitations

Add the link to the original LAPD dataset here before publishing: **https://catalog.data.gov/dataset/crime-data-from-2020-to-present?from_hint=eyJzb3J0IjoicG9wdWxhcml0eSJ9**.

This project analyzes recorded police incidents, not every crime that occurred. Results may be affected by reporting practices, missing information, classification changes, and other limitations in the source data. Geographic and time-based patterns should be interpreted as patterns in recorded incidents rather than definitive measures of criminal activity.

## Author

**Keith Khaliphile Ndebele**

- [GitHub](https://github.com/keithndebele)
- [LinkedIn](https://www.linkedin.com/in/ndebelekeithk/)
- [Portfolio](https://keithkndebeleportfolio.lovable.app)
- https://public.tableau.com/app/profile/keith.khaliphile.keith/vizzes

*Aspiring Data Analyst | SQL | Python | Power BI | Tableau | Machine Learning*
