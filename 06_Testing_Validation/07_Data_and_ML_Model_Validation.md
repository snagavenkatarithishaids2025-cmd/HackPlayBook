# Data and Machine Learning Model Validation

## 1. What Is Data Validation?

Data validation checks whether input data satisfies defined quality and correctness requirements.

Poor-quality data can lead to incorrect application behaviour and unreliable ML predictions.

## 2. Important Data Quality Dimensions

### Completeness

Are required values present?

### Accuracy

Do values correctly represent the information they are supposed to describe?

### Consistency

Are values represented consistently across datasets?

### Validity

Do values follow expected formats and rules?

### Uniqueness

Are duplicate records handled appropriately?

### Timeliness

Is the data sufficiently recent for its intended use?

## 3. Data Validation Checks

Example: Student dataset.

| Field | Validation |
|---|---|
| Student ID | Must be unique |
| Name | Must not be empty |
| Email | Must follow expected format |
| Age | Must be within allowed range |
| CGPA | Must follow the defined range |

## 4. Useful Data Validation Tools

- Pandera
- Great Expectations
- Pydantic
- Deequ

These tools help define and check data expectations.

## 5. What Is ML Model Validation?

ML model validation evaluates whether a machine learning model performs appropriately on data that was not used to train it.

A model should not be judged only by its training performance.

## 6. Dataset Splitting

A common approach is to divide data into:

### Training Set

Used to train the model.

### Validation Set

Used for model selection and hyperparameter tuning.

### Test Set

Used for final evaluation.

The split strategy depends on the problem.

For time-series forecasting, chronological splitting is generally more appropriate than random splitting.

## 7. Common ML Evaluation Metrics

### Classification

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.

### Regression

- MAE.
- MSE.
- RMSE.
- R².

### Clustering

- Silhouette Score.
- Davies-Bouldin Index.

Select metrics based on the actual problem and the cost of different errors.

## 8. Important ML Validation Problems

### Overfitting

The model performs well on training data but poorly on unseen data.

### Underfitting

The model fails to learn important patterns.

### Data Leakage

Information that would not legitimately be available during prediction influences model training or evaluation.

### Class Imbalance

Some classes contain significantly more examples than others.

### Distribution Shift

The data encountered after deployment differs from the training data.

## 9. ML Validation Checklist

- [ ] Data quality checked.
- [ ] Train, validation and test sets defined appropriately.
- [ ] Data leakage investigated.
- [ ] Suitable metrics selected.
- [ ] Model evaluated on unseen data.
- [ ] Baseline comparison performed.
- [ ] Error cases analysed.
- [ ] Model limitations documented.

## 10. Core Principle

A model is useful only when its performance is evaluated using appropriate data, metrics and validation methods.