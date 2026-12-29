# Dataset and Model Archiving

## 1. What Is Dataset Archiving?

Dataset archiving is the process of preserving information about datasets used in a project.

It includes recording dataset sources, versions, licences, descriptions, and relevant processing information.

## 2. What Is Model Archiving?

Model archiving involves preserving trained machine learning models and the information required to understand and reproduce their behaviour.

## 3. Why Is It Important?

- Supports reproducibility.
- Helps future developers understand previous experiments.
- Prevents losing important model versions.
- Preserves dataset information.
- Makes model comparisons easier.
- Supports future improvements.

## 4. What Should Be Archived for a Dataset?

| Information | Description |
|---|---|
| Dataset Name | Name of the dataset |
| Source | Where it was obtained |
| Version | Dataset version |
| Licence | Usage permissions |
| Format | CSV, JSON, Parquet, etc. |
| Description | What the dataset contains |
| Preprocessing | Transformations performed |
| Limitations | Known data quality issues |

## 5. What Should Be Archived for an ML Model?

- Model name.
- Model type.
- Training dataset.
- Model version.
- Training configuration.
- Evaluation metrics.
- Dependencies.
- Known limitations.

## 6. Recommended Folder Structure

```text
project/
│
├── datasets/
│   ├── README.md
│   └── dataset_metadata.json
│
├── models/
│   ├── README.md
│   ├── model_metadata.json
│   └── model_artifacts/
│
└── experiments/
    └── experiment_results.csv
```

## 7. Dataset Metadata Example

```json
{
  "dataset_name": "Example Dataset",
  "source": "Official dataset repository",
  "format": "CSV",
  "version": "1.0",
  "licence": "Check original source",
  "preprocessing": [
    "Missing value handling",
    "Duplicate removal"
  ]
}
```

## 8. Model Metadata Example

```json
{
  "model_name": "Example Classifier",
  "model_type": "Random Forest",
  "dataset": "Example Dataset",
  "version": "1.0",
  "metrics": {
    "accuracy": 0.91
  }
}
```

The metric above is illustrative, not a real experiment result.

## 9. Important Storage Considerations

- Avoid uploading unnecessarily large datasets to GitHub.
- Use appropriate storage for large model files.
- Preserve dataset source information.
- Follow dataset licences.
- Protect sensitive information.
- Keep model versions identifiable.
- Record preprocessing steps.

## 10. Common Mistakes

- Saving datasets without recording their sources.
- Forgetting licence information.
- Overwriting previous model versions.
- Saving models without configuration details.
- Reporting metrics without recording the evaluation method.

## 11. Hackathon Application

After completing a project:

1. Record all dataset sources.
2. Document preprocessing operations.
3. Save relevant model metadata.
4. Record evaluation results.
5. Preserve model versions when useful.
6. Document known limitations.
7. Organise large files appropriately.

## Final Takeaway

Dataset and model archiving preserves the information required to understand, reproduce, evaluate, and improve AI/ML projects.