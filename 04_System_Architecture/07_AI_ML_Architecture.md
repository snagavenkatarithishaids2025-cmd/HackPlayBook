# AI/ML Architecture

## 1. What is AI/ML Architecture?

AI/ML architecture describes how artificial intelligence and machine learning components are integrated into a software application.

A machine learning model should not be treated as the entire application.

It is usually one component inside a larger system.

## 2. Basic ML Workflow

A typical machine learning workflow:

```text
       DATASET
          |
          v
    PREPROCESSING
          |
          v
     MODEL TRAINING
          |
          v
      EVALUATION
          |
          v
    TRAINED MODEL
          |
          v
      INFERENCE
          |
          v
     APPLICATION
```

### Dataset

Contains the information used to train or evaluate the model.

### Preprocessing

Cleans and transforms data into a suitable format.

### Model Training

Uses data to learn patterns.

### Evaluation

Measures how well the model performs.

### Inference

Uses a trained model to generate predictions on new inputs.

## 3. Training vs Inference

These are two different operations.

### Training

The model learns patterns from training data.

Training may require substantial computation.

### Inference

The trained model processes new input and generates a result.

Inference is usually the operation performed when a user interacts with a deployed ML application.

## 4. Integrating ML with a Backend

A common architecture:

```text
        USER
          |
          v
       FRONTEND
          |
          v
      BACKEND API
          |
          v
     INPUT VALIDATION
          |
          v
      ML MODEL
          |
          v
      PREDICTION
          |
          v
      BACKEND API
          |
          v
       FRONTEND
```

The backend controls how the model is accessed.

This prevents the frontend from needing to manage the model directly.

## 5. Model Deployment Approaches

### Approach 1: Model inside the backend

The backend loads the trained model and performs inference.

Suitable for smaller applications.

### Approach 2: Separate model service

The ML model runs in a separate service.

The backend sends requests to it.

Useful when the model has independent resource requirements or deployment needs.

### Approach 3: External AI API

The application sends requests to a managed AI service.

Examples:
- OpenAI API.
- Google AI APIs.
- Hugging Face inference services.

Check pricing, privacy, quotas and service restrictions before integration.

## 6. AI/ML Tools

| Purpose | Examples |
|---|---|
| Data processing | Pandas, NumPy |
| Traditional ML | Scikit-learn |
| Deep learning | PyTorch, TensorFlow |
| Computer vision | OpenCV |
| NLP | Transformers |
| Model tracking | MLflow |
| Model serving | FastAPI, managed inference services |

## 7. Model Evaluation

Choose evaluation metrics based on the problem.

### Classification

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion matrix.

### Regression

- MAE.
- MSE.
- RMSE.
- R².

### Important

A high training score does not prove that a model will perform well on unseen data.

Use suitable validation and test data.

## 8. Model Versioning

Different versions of a model may behave differently.

Record:
- Model version.
- Training dataset.
- Training date.
- Features used.
- Evaluation metrics.
- Configuration.
- Model file location.

This helps reproduce and investigate model behaviour.

## 9. Important ML Engineering Risks

### Data Leakage

Information from outside the training process improperly influences model learning or evaluation.

### Data Drift

The distribution of incoming data changes over time.

### Model Drift

Model performance can degrade as real-world conditions change.

### Poor Generalization

A model performs well on training data but poorly on unseen data.

### Inference Failure

The model may fail because of invalid inputs, missing dependencies or resource limitations.

## 10. ML Integration Checklist

- [ ] Dataset understood.
- [ ] Preprocessing defined.
- [ ] Model selected.
- [ ] Evaluation completed.
- [ ] Model version recorded.
- [ ] Input validation implemented.
- [ ] Inference integrated.
- [ ] Prediction errors handled.
- [ ] Model limitations documented.

## Expected Output

A practical ML integration architecture that connects data, models, backend services and application users.