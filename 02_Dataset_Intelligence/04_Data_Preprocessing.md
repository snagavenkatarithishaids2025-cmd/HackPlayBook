# 04 — Data Preprocessing

## 1. Introduction

Data preprocessing is the process of converting raw data into a clean, consistent and usable format.

Real-world datasets often contain:
- Missing values
- Duplicate records
- Incorrect data types
- Inconsistent formats
- Outliers
- Incorrect labels
- Unnecessary columns
- Noisy or irrelevant information

Poor-quality data can lead to inaccurate predictions, unreliable applications and misleading results.

**Objective:** Build a systematic preprocessing workflow that can be reused across hackathon projects.

---

## 2. Understand the Dataset Before Processing

Never start modifying a dataset immediately after downloading it.

First, understand its structure and quality.

### Initial inspection

Check:

1. Number of rows and columns.
2. Column names.
3. Data types.
4. Missing-value count.
5. Duplicate records.
6. Unique values in categorical columns.
7. Numerical value distributions.
8. Dataset size.
9. Target variable, if applicable.

### Useful Python libraries

| Library | Purpose |
|---|---|
| Pandas | Data inspection and manipulation |
| NumPy | Numerical operations |
| Polars | Fast DataFrame processing |
| DuckDB | Querying large datasets |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |

### Initial inspection example

```python
import pandas as pd

df = pd.read_csv("dataset.csv")

print(df.shape)
print(df.head())
print(df.info())
print(df.describe())
print(df.isnull().sum())
print(df.duplicated().sum())
```

---

## 3. Handling Missing Values

Missing values occur when information is unavailable or was not collected.

Example:

| Name | Age | City |
|---|---:|---|
| Arun | 20 | Chennai |
| Ravi | NaN | Coimbatore |
| Priya | 21 | NaN |

### Common approaches

**A. Remove missing records**

Useful when only a small number of records are incomplete and removing them will not introduce bias.

**B. Mean imputation**

Replace missing numerical values with the mean.

**C. Median imputation**

Replace missing numerical values with the median. Often useful when the distribution contains extreme values.

**D. Mode imputation**

Replace missing categorical values with the most frequent category.

**E. Missing-value indicator**

Create an additional column indicating whether a value was originally missing.

### Important

Do not blindly fill every missing value.

First investigate:
- Why is the value missing?
- Is missingness meaningful?
- Will removing records introduce bias?
- Is the chosen replacement appropriate?

---

## 4. Removing Duplicate Records

Duplicate records can distort analysis and model training.

Example:

| ID | Name | Age |
|---|---|---:|
| 101 | Arun | 20 |
| 102 | Ravi | 21 |
| 101 | Arun | 20 |

Possible solution:

```python
df = df.drop_duplicates()
```

Before removing duplicates, determine whether records are genuinely identical or represent separate events.

For example, two transactions by the same customer may be valid separate records.

---

## 5. Correcting Data Types

Incorrect data types can create processing errors.

Example:

| Column | Incorrect Type | Correct Type |
|---|---|---|
| Age | String | Integer |
| Price | String | Float |
| Date | String | Datetime |
| Is_Active | Integer | Boolean |

Example:

```python
df["Age"] = pd.to_numeric(df["Age"], errors="coerce")

df["Date"] = pd.to_datetime(
    df["Date"],
    errors="coerce"
)
```

Always validate conversions because invalid values may become missing values.

---

## 6. Standardising Data Formats

Different sources may represent the same information differently.

Examples:

- Chennai, chennai, CHENNAI
- Male, M, male
- Dates represented as DD-MM-YYYY and YYYY-MM-DD
- Distance represented in kilometres and miles
- Currency values represented in different units

### Standardisation techniques

- Convert text to a consistent case.
- Remove unnecessary whitespace.
- Standardise date formats.
- Convert measurements into common units.
- Standardise category names.
- Validate numerical ranges.

Example:

```python
df["City"] = (
    df["City"]
    .str.strip()
    .str.lower()
)
```

**Important:** Standardisation must preserve the original meaning of the data.

---

## 7. Handling Outliers

Outliers are observations that differ significantly from the general distribution.

Example:

Most recorded ages are between 18 and 60, but one record contains an age of 500.

Possible causes:
- Data-entry mistakes.
- Measurement errors.
- Rare but genuine observations.
- Unusual events.

### Detection methods

1. Interquartile Range (IQR).
2. Z-score.
3. Box plots.
4. Domain-specific validation.

### IQR method

- Q1 = 25th percentile.
- Q3 = 75th percentile.
- IQR = Q3 - Q1.

Potential outliers fall below:

`Q1 - 1.5 × IQR`

or above:

`Q3 + 1.5 × IQR`

Do not automatically delete outliers. Investigate whether they are genuine and relevant to the problem.

---

## 8. Encoding Categorical Variables

Machine learning algorithms often require numerical inputs.

Categorical data must therefore be converted into suitable numerical representations.

### A. Label Encoding

Assign numerical labels to categories.

Example:

| Category | Encoded |
|---|---:|
| Low | 0 |
| Medium | 1 |
| High | 2 |

Suitable for genuinely ordered categories.

### B. One-Hot Encoding

Create separate binary columns for categories.

Example:

| City | Chennai | Mumbai | Delhi |
|---|---:|---:|---:|
| Chennai | 1 | 0 | 0 |
| Mumbai | 0 | 1 | 0 |
| Delhi | 0 | 0 | 1 |

Suitable for categories without a natural order.

### C. Target Encoding

Replace categories using statistics derived from the target variable.

This requires careful implementation because it can introduce data leakage. Use appropriate cross-validation or training-only fitting.

---

## 9. Feature Scaling

Features may have very different numerical ranges.

Example:

| Feature | Range |
|---|---|
| Age | 18–60 |
| Salary | 10,000–100,000 |
| Experience | 0–30 |

Some algorithms are sensitive to differences in feature scale.

### A. Standardisation

Transforms values to have approximately:
- Mean = 0
- Standard deviation = 1

### B. Min-Max Normalisation

Transforms values into a specified range, commonly 0 to 1.

### C. Robust Scaling

Uses the median and interquartile range.

Useful when data contains outliers.

### Model dependency

Scaling is especially important for algorithms such as:
- K-Nearest Neighbours.
- Support Vector Machines.
- Logistic Regression.
- Neural Networks.

Tree-based models such as Decision Trees and Random Forests generally do not require feature scaling.

---

## 10. Text, Image and Time-Series Preprocessing

Different data types require different preprocessing strategies.

### A. Text Data

Common operations:
- Remove unnecessary whitespace.
- Handle missing text.
- Tokenisation.
- Normalisation.
- Stop-word removal where appropriate.
- Convert text into numerical representations.

Useful tools:
- NLTK.
- spaCy.
- Hugging Face Transformers.

### B. Image Data

Common operations:
- Resize images.
- Standardise image dimensions.
- Normalise pixel values.
- Handle corrupted images.
- Apply appropriate augmentation during training.

Useful tools:
- OpenCV.
- Pillow.
- torchvision.

### C. Time-Series Data

Common operations:
- Parse timestamps.
- Sort observations chronologically.
- Handle missing time intervals.
- Resample data when appropriate.
- Extract temporal features.
- Check for irregular sampling.

Examples of temporal features:
- Hour.
- Day.
- Month.
- Day of the week.
- Seasonal indicators.

---

## 11. Feature Engineering

Feature engineering means creating useful features from existing data to improve analysis or model performance.

Example:

Existing columns:

| Date | Start_Time | End_Time |
|---|---|---|

New feature:

`Duration = End_Time - Start_Time`

Other examples:

- Extracting age groups from age.
- Calculating total spending from transaction records.
- Creating monthly trends from daily observations.
- Combining relevant numerical measurements.
- Extracting text length from text columns.

Feature engineering should be based on the actual problem, not random transformations.

---

## 12. Handling Imbalanced Datasets

A dataset is imbalanced when some target classes have significantly more observations than others.

Example:

| Class | Records |
|---|---:|
| Normal | 9,000 |
| Fraud | 1,000 |

A model may perform poorly on the minority class even when overall accuracy appears high.

### Common approaches

1. Class weighting.
2. Random oversampling.
3. Random undersampling.
4. SMOTE and other suitable synthetic sampling methods.
5. Selecting appropriate evaluation metrics.

Useful evaluation metrics:
- Precision.
- Recall.
- F1-score.
- Confusion matrix.
- PR-AUC.

**Important:** Apply resampling only to the training data, never to the validation or test sets.

---

## 13. Preventing Data Leakage

Data leakage happens when information from outside the training process influences model training.

It can produce misleadingly high evaluation scores.

### Common causes

- Scaling the entire dataset before splitting.
- Imputing using statistics calculated from all records.
- Using future information to predict past events.
- Including target-derived information in input features.
- Resampling before splitting.

### Correct workflow

1. Separate features and target.
2. Split into training, validation and test sets.
3. Fit preprocessing transformations using training data only.
4. Apply the fitted transformations to validation and test data.
5. Train and evaluate the model.

For time-series problems, use chronological splits rather than random splitting when future observations must not influence past predictions.

---

## 14. Building Reusable Preprocessing Pipelines

A preprocessing pipeline combines multiple transformations into a repeatable workflow.

Instead of manually repeating operations, define the transformations once.

### Useful library

Scikit-learn provides:
- Pipeline.
- ColumnTransformer.
- SimpleImputer.
- StandardScaler.
- OneHotEncoder.

Example:

```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder

numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

categorical_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore"))
])

preprocessor = ColumnTransformer([
    ("numeric", numeric_pipeline, ["Age", "Salary"]),
    ("categorical", categorical_pipeline, ["City"])
])
```

The pipeline can then be fitted on training data and reused for validation and test data.

---

## 15. Data Quality Validation

After preprocessing, validate the resulting dataset.

Check:

- Missing-value count.
- Duplicate count.
- Data types.
- Valid ranges.
- Category consistency.
- Schema consistency.
- Unexpected changes in row counts.
- Target distribution.
- Data integrity.

### Useful tools

| Tool | Purpose |
|---|---|
| Pandas | Basic validation |
| Great Expectations | Data quality checks |
| Pandera | DataFrame schema validation |
| DVC | Data and pipeline versioning |
| DuckDB | Data