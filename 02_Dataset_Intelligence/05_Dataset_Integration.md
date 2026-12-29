# 05 — Dataset Integration

## 1. Introduction

Dataset integration is the process of combining information from multiple datasets, databases, APIs or other sources into a unified data source.

In hackathons, a single dataset may not contain every attribute required by the problem statement.

For example, a climate forecasting application may require:

- Historical weather information.
- Geographic information.
- Population information.
- Air-quality measurements.
- Rainfall records.

These attributes may exist across different sources.

Dataset integration helps bring this information together.

**Objective:** Build a reliable process for discovering, combining and managing multiple data sources.

---

## 2. Why Dataset Integration Is Required

A single dataset may have:

- Missing attributes.
- Limited historical records.
- Insufficient geographical coverage.
- Different update frequencies.
- Limited number of observations.

Combining suitable sources can improve data coverage and provide additional context.

### Example

Suppose we are building an EV charging demand prediction system.

Dataset A:

| Location | Date | Temperature |
|---|---|---|

Dataset B:

| Location | Date | EV Charging Demand |
|---|---|---|

Dataset C:

| Location | Population |
|---|---|

Together, these sources provide more information for analysing EV charging demand.

---

## 3. Types of Dataset Integration

### A. Vertical Integration

Combining datasets by adding more rows.

Useful when multiple datasets contain the same columns but different records.

Example:

Dataset A contains January records.

Dataset B contains February records.

The datasets can be appended into one dataset.

### B. Horizontal Integration

Combining datasets by adding more columns.

Useful when different sources contain different attributes for the same entities.

Example:

Dataset A contains customer information.

Dataset B contains customer transaction information.

The datasets can be joined using a common customer identifier.

### C. Multi-Source Integration

Combining information from different types of sources:

- CSV files.
- Excel files.
- Public APIs.
- Databases.
- Cloud storage.
- Government datasets.
- Sensor data.

---

## 4. Identifying Common Attributes

Before combining datasets, identify common attributes.

These attributes are used to establish relationships between records.

Examples:

- Customer ID.
- Product ID.
- Location ID.
- Date.
- Geographic coordinates.
- Transaction ID.

### Example

Dataset A:

| City | Date | Temperature |
|---|---|---|

Dataset B:

| City | Date | Rainfall |
|---|---|---|

Common attributes:

- City.
- Date.

These can be used as join keys.

**Important:** Similar column names do not guarantee that the values have identical meanings.

Validate the actual contents before integration.

---

## 5. Dataset Joining Techniques

### A. Inner Join

Returns only records that have matching keys in both datasets.

### B. Left Join

Returns all records from the left dataset and matching records from the right dataset.

### C. Right Join

Returns all records from the right dataset and matching records from the left dataset.

### D. Full Outer Join

Returns all records from both datasets, including unmatched records.

### E. Concatenation

Combines datasets by stacking rows or columns.

### Python example

```python
import pandas as pd

weather = pd.read_csv("weather.csv")
rainfall = pd.read_csv("rainfall.csv")

combined = pd.merge(
    weather,
    rainfall,
    on=["City", "Date"],
    how="inner"
)

print(combined.head())
```

Choose the join type according to the problem requirements.

---

## 6. Challenges in Dataset Integration

### A. Different Formats

One dataset may be CSV, another JSON and another Excel.

Solution: Convert sources into compatible structures.

### B. Different Units

One source may represent distance in kilometres while another uses miles.

Solution: Standardise units before integration.

### C. Different Naming Conventions

Examples:

- Chennai.
- chennai.
- CHENNAI.

Solution: Standardise values and establish mapping rules.

### D. Missing Records

One source may not contain information for every entity.

Solution: Investigate missing matches and choose an appropriate handling strategy.

### E. Duplicate Records

Multiple sources may contain the same observations.

Solution: Identify duplicates using appropriate identifiers and business rules.

### F. Different Time Zones

Timestamp values may use different time zones.

Solution: Standardise timestamps, preferably using UTC internally where appropriate.

### G. Different Granularity

One dataset may contain daily observations while another contains monthly observations.

Solution: Aggregate or transform data to a common time resolution where scientifically appropriate.

---

## 7. API and Dataset Integration

Some projects require both static datasets and live API information.

Example: A smart traffic prediction application.

Static dataset:
- Historical traffic.
- Road information.
- Previous accident records.

Live API:
- Current weather.
- Current traffic conditions.
- Location information.

Possible architecture:

```text
Historical Dataset ─┐
Weather API ─────────┤
Traffic API ─────────┼── Data Integration Layer
Location Dataset ────┘
                            |
                     Data Transformation
                            |
                      Unified Dataset
                            |
                    ML / Application Layer
```

Useful tools:

- Python Requests.
- Pandas.
- SQLAlchemy.
- DuckDB.
- Airbyte.
- Apache Airflow.
- Prefect.

---

## 8. Data Integration Architecture

A reusable integration architecture can contain the following components.

### 1. Source Layer

Collects data from different sources.

### 2. Extraction Layer

Downloads or retrieves the required records.

### 3. Transformation Layer

Standardises formats, names, units and data types.

### 4. Integration Layer

Combines datasets using appropriate relationships.

### 5. Validation Layer

Checks consistency, missing records and duplicate information.

### 6. Storage Layer

Stores the unified dataset.

### 7. Consumption Layer

Makes the data available to:

- Machine learning models.
- Backend services.
- Analytics dashboards.
- Applications.
- AI agents.

---

## 9. Data Provenance

Data provenance describes where the data originated and how it was processed.

For every integrated dataset, record:

- Original source.
- Source URL or API endpoint.
- Collection date.
- Dataset version.
- Licence.
- Transformation performed.
- Integration method.
- Responsible module or script.

This helps establish transparency and reproducibility.

---

## 10. Integration Best Practices

1. Understand each source before combining it.
2. Identify reliable common keys.
3. Standardise data types and units.
4. Check duplicates before joining.
5. Avoid accidental row multiplication.
6. Preserve original source information.
7. Validate the integrated dataset.
8. Document integration decisions.
9. Respect source licences and API terms.
10. Keep integration code reusable.

---

## 11. Hackathon Dataset Integration Workflow

Step 1: Identify missing attributes in the primary dataset.

Step 2: Search for suitable supplementary datasets.

Step 3: Verify the relevance and reliability of each source.

Step 4: Identify common attributes.

Step 5: Standardise formats, units and identifiers.

Step 6: Select the appropriate joining method.

Step 7: Integrate the sources.

Step 8: Check missing and duplicated records.

Step 9: Validate the resulting dataset.

Step 10: Document source information and transformations.

---

## 12. Future HackPlayBook Automation

The Dataset Intelligence module can eventually:

1. Identify missing attributes from a problem statement.
2. Recommend supplementary datasets.
3. Compare dataset schemas.
4. Identify possible joining keys.
5. Detect incompatible units and formats.
6. Recommend integration strategies.
7. Generate integration code.
8. Detect duplicate records after integration.
9. Generate an integration quality report.

### Expected Output

```text
DATASET INTEGRATION REPORT

Primary Dataset:
weather.csv

Supplementary Dataset:
rainfall.csv

Common Attributes:
- City
- Date

Integration Method:
Left Join

Potential Issues:
- 120 unmatched records
- Different date formats
- Duplicate city-date combinations

Recommendation:
Standardise dates and investigate
unmatched records before final integration.

Status:
Requires validation.
```

---

## 13. Final Principle

Dataset integration is not simply combining files.

It is about combining relevant information while preserving accuracy, consistency, source identity and meaning.

**Remember: Discover → Compare → Standardise → Integrate → Validate.**