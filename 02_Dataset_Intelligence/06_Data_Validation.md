# 06 — Data Validation

## 1. Introduction

Data validation is the process of checking whether collected, processed and integrated data satisfies predefined quality requirements.

A dataset may contain thousands or millions of records but still be unsuitable for a project.

Validation helps identify incorrect, incomplete, inconsistent or unreliable information.

**Objective:** Establish a systematic data quality checking process before data is used by an application or machine learning model.

---

## 2. Why Data Validation Matters

Incorrect data can lead to:

- Inaccurate predictions.
- Incorrect analytics.
- Application failures.
- Misleading visualisations.
- Unreliable recommendations.
- Poor model performance.

For hackathon projects, validation is particularly important when combining datasets from multiple sources.

---

## 3. Dimensions of Data Quality

### A. Completeness

Checks whether required information is present.

Example:

A customer dataset requires:

- Customer ID.
- Name.
- Email.

Records without required identifiers may be invalid.

### B. Accuracy

Checks whether values correctly represent real-world information.

Example:

A temperature record of 250°C may be invalid for a dataset describing ordinary outdoor weather conditions.

### C. Consistency

Checks whether information follows consistent formats and rules.

Example:

A city represented as Chennai, chennai and CHENNAI.

### D. Validity

Checks whether values follow predefined rules.

Example:

Age must be a non-negative integer within an appropriate domain range.

### E. Uniqueness

Checks whether records that should be unique contain duplicates.

Example:

A transaction ID should uniquely identify a transaction.

### F. Timeliness

Checks whether information is sufficiently recent for the intended application.

Example:

A live traffic application cannot depend entirely on outdated traffic observations.

### G. Integrity

Checks whether relationships between datasets remain valid.

Example:

Every order's customer ID should refer to an existing customer record.

---

## 4. Schema Validation

A schema defines the expected structure of a dataset.

It specifies:

- Column names.
- Data types.
- Required fields.
- Allowed values.
- Constraints.
- Relationships.

Example:

```text
Dataset: customers

Customer_ID:
    Type: Integer
    Required: Yes
    Unique: Yes

Name:
    Type: String
    Required: Yes

Age:
    Type: Integer
    Required: Yes
    Minimum: 0

Email:
    Type: String
    Required: Yes
```

Schema validation helps detect unexpected structural changes.

---

## 5. Missing Value Validation

Check:

1. Which columns contain missing values?
2. How many records are affected?
3. What percentage of each column is missing?
4. Are required fields missing?
5. Are missing values concentrated in specific groups?

Example:

```python
import pandas as pd

df = pd.read_csv("dataset.csv")

missing_count = df.isnull().sum()

missing_percentage = (
    df.isnull().mean() * 100
)

print(missing_count)
print(missing_percentage)
```

Set acceptable missing-value thresholds based on the dataset and problem.

There is no universal threshold suitable for every project.

---

## 6. Duplicate Validation

Identify duplicate records.

```python
duplicate_count = df.duplicated().sum()

print("Duplicates:", duplicate_count)
```

For specific identifiers:

```python
duplicate_ids = df[
    df["Customer_ID"].duplicated()
]
```

Investigate whether duplicates are genuine errors or valid repeated events.

---

## 7. Range and Constraint Validation

Check whether numerical values satisfy expected conditions.

Examples:

- Age cannot be negative.
- Quantity cannot be negative for ordinary inventory records.
- Rating must follow its defined scale.
- Latitude must fall within -90 to 90.
- Longitude must fall within -180 to 180.

Example:

```python
invalid_age = df[
    (df["Age"] < 0) |
    (df["Age"] > 120)
]

print(invalid_age)
```

The correct limits should be determined by the actual domain.

---

## 8. Format Validation

Validate:

- Email formats.
- Phone number formats.
- Date formats.
- Postal codes.
- Identifiers.
- Currency representations.

Do not assume that every value that looks correct is valid.

For important identifiers, use source-specific validation rules whenever available.

---

## 9. Cross-Dataset Validation

When multiple datasets are integrated, verify that relationships remain consistent.

Example:

Dataset A:

```text
Customer_ID
101
102
103
```

Dataset B:

```text
Customer_ID
101
102
105
```

Customer 105 does not exist in Dataset A.

This may indicate:
- An unmatched record.
- An incomplete primary dataset.
- An incorrect identifier.
- A valid independent record.

Investigate before deciding whether the record should be removed.

---

## 10. Statistical Validation

Statistical checks help identify unusual distributions and unexpected changes.

Common checks:

- Mean.
- Median.
- Standard deviation.
- Minimum and maximum.
- Percentiles.
- Frequency distribution.
- Correlation.
- Class distribution.

Visualisation methods:

- Histograms.
- Box plots.
- Scatter plots.
- Bar charts.
- Correlation heatmaps.

Statistical anomalies should be investigated rather than automatically treated as errors.

---

## 11. Machine Learning Data Validation

Machine learning projects require additional checks.

### A. Feature Validation

Ensure that required features exist and contain suitable values.

### B. Target Validation

Verify that target labels follow the expected categories or numerical ranges.

### C. Class Distribution

Check whether the target classes are imbalanced.

### D. Data Leakage

Verify that training features do not contain information unavailable at prediction time.

### E. Train-Test Separation

Ensure that training and evaluation records are appropriately separated.

### F. Distribution Shift

Check whether the evaluation or production data differs significantly from the training data.

---

## 12. Automated Data Validation Tools

### A. Great Expectations

Used to define and execute data quality expectations.

### B. Pandera

Used to validate DataFrame schemas and constraints.

### C. Pydantic

Used for validating structured application data.

### D. Deequ

Used for large-scale data quality checks, particularly in Spark environments.

### E. Evidently

Used for evaluating data and machine learning model behaviour, including data drift.

### F. Custom Python Validation

Useful for small projects and domain-specific rules.

Official resources:

- Great Expectations: https://greatexpectations.io/
- Pandera: https://pandera.readthedocs.io/
- Pydantic: https://docs.pydantic.dev/
- Deequ: https://github.com/awslabs/deequ
- Evidently: https://www.evidentlyai.com/

---

## 13. Data Validation Pipeline

A reusable validation workflow:

```text
Input Dataset
      |
      v
Schema Validation
      |
      v
Missing Value Checks
      |
      v
Duplicate Checks
      |
      v
Range and Format Checks
      |
      v
Cross-Dataset Checks
      |
      v
Statistical Checks
      |
      v
Validation Report
      |
      v
Pass / Warning / Fail
```

### Validation Status

**PASS:** All critical checks satisfy the defined requirements.

**WARNING:** Non-critical issues require investigation.

**FAIL:** One or more critical requirements are violated.

A warning should not automatically prevent processing. A failure should trigger the appropriate corrective action.

---

## 14. Example Validation Report

```text
DATA QUALITY REPORT

Dataset:
customer_data.csv

Total Records:
10,000

Total Columns:
8

Checks:

Schema Validation:
PASS

Missing Values:
WARNING

Duplicate Records:
PASS

Data Types:
PASS

Range Validation:
FAIL

Cross-Dataset Integrity:
WARNING

Overall Status:
REQUIRES ATTENTION

Issues:

1. Missing values detected in Email.
2. Invalid age values detected.
3. Some customer IDs do not match the
   reference dataset.

Recommended Actions:

1. Investigate missing email values.
2. Review invalid age records.
3. Verify unmatched customer IDs.
```

---

## 15. Hackathon Validation Checklist

Before integrating data into the application:

- [ ] Dataset structure verified.
- [ ] Required columns available.
- [ ] Data types checked.
- [ ] Missing values analysed.
- [ ] Duplicate records investigated.
- [ ] Numerical ranges checked.
- [ ] Category values standardised.
- [ ] Source reliability checked.
- [ ] Dataset licences reviewed.
- [ ] Integration relationships verified.
- [ ] Target distribution analysed.
- [ ] Data leakage risks checked.
- [ ] Validation report generated.

---

## 16. Future HackPlayBook Automation

HackPlayBook should eventually support an automated data validation engine.

### Proposed capabilities

1. Automatically detect dataset structure.
2. Generate validation rules.
3. Check missing values.
4. Identify duplicate records.
5. Detect invalid numerical ranges.
6. Validate data types.
7. Compare schemas across datasets.
8. Identify integration problems.
9. Detect possible distribution shifts.
10. Generate a quality score with explanations.
11. Recommend corrective actions.

### Proposed Output

```text
HACKPLAYBOOK DATA VALIDATION ENGINE

Dataset:
project_dataset.csv

Quality Dimensions:

Completeness: 92%
Consistency: 96%
Uniqueness: 99%
Validity: 94%

Critical Issues:
- 2 invalid columns
- 1 missing required attribute

Warnings:
- Potential outliers
- Unusual category distribution

Recommendation:
Review critical issues before model training.

Status:
WARNING
```

Quality scores should be based on clearly defined checks and weights, not arbitrary AI-generated numbers.

---

## 17. Final Principle

Data validation is not a one-time operation.

It should happen during collection, preprocessing, integration, model development and production.

**Remember: Define Rules → Check Data → Identify Issues → Correct → Validate Again.**