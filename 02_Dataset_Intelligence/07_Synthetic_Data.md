# 07 — Synthetic Data

## 1. Introduction

Synthetic data is artificially generated data that imitates selected characteristics of real-world data.

It is created using statistical methods, simulations, rule-based systems or machine learning models.

Synthetic data can be useful when real datasets are:

- Unavailable.
- Incomplete.
- Too small.
- Expensive to collect.
- Restricted by privacy requirements.
- Missing important scenarios.

**Objective:** Understand how to generate, evaluate and responsibly use synthetic data in hackathon projects.

---

## 2. Why Synthetic Data Is Useful

### A. Missing Data Availability

Sometimes a project requires attributes that cannot be found in available datasets.

Synthetic data can help simulate those attributes when suitable assumptions can be justified.

### B. Limited Dataset Size

A small dataset may be insufficient for testing certain application workflows.

Synthetic records can help expand test scenarios.

### C. Rare Scenarios

Some events occur very rarely.

Synthetic data can help simulate such scenarios for testing.

### D. Application Development

Developers can use artificial records to test:

- Dashboards.
- Backend APIs.
- Database operations.
- Search functionality.
- Application workflows.

### E. Privacy Considerations

Synthetic data may reduce exposure of personal information when generated appropriately.

However, synthetic data is not automatically anonymous or privacy-safe. Some generation methods can reproduce information from their training data.

---

## 3. Types of Synthetic Data Generation

### A. Rule-Based Generation

Data is generated using predefined conditions.

Example:

```python
import random

ages = [
    random.randint(18, 60)
    for _ in range(1000)
]
```

Useful for simple testing and controlled scenarios.

### B. Statistical Generation

Data is generated using statistical distributions.

Example:

```python
import numpy as np

temperatures = np.random.normal(
    loc=30,
    scale=5,
    size=1000
)
```

Here:
- Mean = 30.
- Standard deviation = 5.
- Number of generated values = 1,000.

This is an illustrative distribution, not a claim about real temperature behaviour.

### C. Simulation-Based Generation

Data is generated using a mathematical or computational model of a real-world process.

Examples:

- Traffic simulation.
- Weather simulation.
- Manufacturing simulation.
- Energy consumption simulation.

### D. Machine Learning-Based Generation

Models learn patterns from existing datasets and generate new records.

Examples:

- Generative Adversarial Networks (GANs).
- Variational Autoencoders (VAEs).
- Diffusion models.
- Autoregressive models.

### E. Large Language Model-Based Generation

Language models can generate structured example records, text samples and test cases.

Generated outputs must be checked for correctness and consistency.

---

## 4. Synthetic Data Generation Workflow

```text
Define Project Requirements
          |
          v
Identify Required Attributes
          |
          v
Understand Available Real Data
          |
          v
Select Generation Method
          |
          v
Generate Synthetic Records
          |
          v
Validate Generated Data
          |
          v
Compare with Real Data
          |
          v
Document Assumptions
          |
          v
Use in Appropriate Context
```

---

## 5. Understanding Real Data Before Generation

When real data is available, study its characteristics before generating synthetic records.

Analyse:

- Numerical distributions.
- Categorical frequencies.
- Relationships between attributes.
- Missing-value patterns.
- Temporal behaviour.
- Valid value ranges.
- Rare events.

Synthetic data should reflect relevant relationships rather than merely matching individual column distributions.

For example, randomly generating age and income independently may create unrealistic combinations if the real problem contains a relationship between them.

---

## 6. Synthetic Data Generation Tools

### A. Faker

Generates realistic-looking fake information for software testing.

Examples:
- Names.
- Addresses.
- Email addresses.
- Company names.

Official documentation:

https://faker.readthedocs.io/

### B. SDV

Synthetic Data Vault provides tools for generating synthetic tabular, relational and time-series data.

Official documentation:

https://docs.sdv.dev/

### C. NumPy

Useful for generating numerical values and statistical simulations.

https://numpy.org/doc/

### D. Scikit-learn

Provides datasets, sampling utilities and tools useful for generating or experimenting with artificial data.

https://scikit-learn.org/

### E. PyTorch

Can be used to develop custom generative models.

https://pytorch.org/

### F. SimPy

Useful for discrete-event simulations.

https://simpy.readthedocs.io/

---

## 7. Synthetic Data for Different Domains

### A. Healthcare

Potential applications:
- Testing patient management systems.
- Testing appointment workflows.
- Simulating medical records for software demonstrations.

Synthetic records must not be presented as real clinical evidence.

### B. Finance

Potential applications:
- Testing transaction processing.
- Simulating payment workflows.
- Testing fraud detection software.

Synthetic transactions should not be treated as proof of real fraud patterns.

### C. Transportation

Potential applications:
- Simulating vehicle movement.
- Testing route planning.
- Creating traffic scenarios.

### D. Energy

Potential applications:
- Simulating energy consumption.
- Testing demand forecasting systems.
- Modelling hypothetical EV charging patterns.

### E. Social Media

Potential applications:
- Testing content recommendation systems.
- Simulating user interactions.
- Testing application interfaces.

Synthetic engagement records should not be presented as actual platform performance.

---

## 8. Evaluating Synthetic Data Quality

Generating data is not enough.

The generated data must be evaluated before use.

### A. Statistical Similarity

Compare the distributions of real and synthetic datasets.

Possible metrics:
- Mean difference.
- Standard deviation difference.
- Distribution distance.
- Kolmogorov-Smirnov statistic.

### B. Correlation Similarity

Check whether relationships between variables are preserved.

### C. Structural Validity

Verify:
- Required columns.
- Data types.
- Valid ranges.
- Referential integrity.
- Unique identifiers.

### D. Utility Evaluation

Check whether synthetic data is useful for its intended task.

For example, compare model performance when trained on real data and synthetic data, using a carefully designed evaluation process.

### E. Privacy Evaluation

Check whether the generation process exposes information about original records.

This is especially important when using sensitive source datasets.

---

## 9. Synthetic Data vs Real Data

| Aspect | Real Data | Synthetic Data |
|---|---|---|
| Origin | Actual observations | Artificial generation |
| Collection | Real-world sources | Rules, models or simulations |
| Authenticity | Represents observed events | Represents generated scenarios |
| Availability | May be limited | Can be generated |
| Privacy | May contain personal information | May reduce exposure, but requires testing |
| Accuracy | Depends on collection quality | Depends on generation quality |
| Use | Analysis and real-world modelling | Testing, simulation and supplementary modelling |

Synthetic data does not automatically replace real-world observations.

The appropriate choice depends on the project's objective.

---

## 10. Important Limitations

### A. Unrealistic Records

Poor generation methods can produce impossible combinations.

### B. Bias

Synthetic data may reproduce biases present in the original dataset.

### C. Incorrect Relationships

Individual columns may look realistic while relationships between them are incorrect.

### D. Privacy Risks

Synthetic records may reveal information from original training data if generation is not properly designed.

### E. Misleading Evaluation

Testing a model only on synthetic data may not demonstrate real-world performance.

### F. False Confidence

A large synthetic dataset does not automatically mean that a model will become more accurate.

---

## 11. Responsible Synthetic Data Usage

Follow these principles:

1. Clearly label synthetic records.
2. Document generation methods.
3. Record assumptions and limitations.
4. Validate generated values.
5. Preserve important statistical relationships.
6. Evaluate privacy risks.
7. Do not claim synthetic observations are real.
8. Do not use synthetic test data as a substitute for independent real-world evaluation.
9. Keep real and synthetic records distinguishable.
10. Document the proportion of synthetic data used.

---

## 12. Hackathon Synthetic Data Strategy

Use this decision process:

### Situation 1: Suitable Real Dataset Exists

Use the real dataset.

Synthetic data may be used for application testing or carefully justified supplementary scenarios.

### Situation 2: Some Attributes Are Missing

Search for supplementary sources first.

If unavailable, consider generating those attributes only when defensible assumptions exist.

Clearly document the limitations.

### Situation 3: Dataset Is Too Small

Investigate whether the dataset is representative.

Consider suitable augmentation or synthetic generation, but validate its effect.

### Situation 4: Application Needs Test Records

Generate synthetic records to test interfaces, APIs and database operations.

### Situation 5: Rare Scenarios Are Needed

Use simulation or synthetic generation to test system behaviour under hypothetical scenarios.

Do not treat simulated outcomes as actual observed evidence.

---

## 13. Example: Synthetic EV Charging Dataset

Suppose we are developing an EV charging demand forecasting application.

Required columns:

| Column | Description |
|---|---|
| Station_ID | Charging station identifier |
| Timestamp | Observation time |
| Temperature | Recorded or simulated temperature |
| Energy_Consumed | Energy consumption |
| Charging_Sessions | Number of sessions |
| Day_Type | Weekday or weekend |

Possible generation process:

1. Define the schema.
2. Define realistic value ranges.
3. Establish relationships between relevant variables.
4. Generate hypothetical observations.
5. Validate timestamps and numerical values.
6. Check statistical distributions.
7. Compare against available real observations.
8. Label the dataset as synthetic.

This dataset can help test the application's pipeline.

However, it should not be presented as actual EV charging demand.

---

## 14. Future HackPlayBook Automation

HackPlayBook can eventually include a Synthetic Data Intelligence component.

### Proposed capabilities

1. Identify missing attributes.
2. Determine whether synthetic generation is appropriate.
3. Recommend suitable generation methods.
4. Suggest tools and libraries.
5. Generate sample schemas.
6. Produce synthetic records.
7. Validate generated data.
8. Compare synthetic and real distributions.
9. Identify possible unrealistic relationships.
10. Generate a synthetic data report.

### Expected Output

```text
SYNTHETIC DATA REPORT

Project:
EV Charging Demand Prediction

Required Attributes:
- Station_ID
- Timestamp
- Temperature
- Energy_Consumed
- Charging_Sessions

Generation Method:
Statistical + Rule-Based

Generated Records:
5,000

Validation:
Schema: PASS
Data Types: PASS
Ranges: PASS
Relationships: REQUIRES REVIEW

Data Classification:
SYNTHETIC

Recommendation:
Use for pipeline development and testing.
Validate against real observations before
using it for predictive claims.
```

---

## 15. Final Principle

Synthetic data is a useful engineering tool, but it must be used responsibly.

Its purpose is to support development, simulation and carefully evaluated modelling, not to manufacture evidence.

**Remember: Define → Generate → Validate → Compare → Document.**