# System Requirements to Architecture

## 1. Purpose

A problem statement tells us what needs to be solved.

Requirements explain what the system must do.

Architecture explains how the system will be organized to achieve those requirements.

This document explains how to convert requirements into a technical structure.

## 2. Step 1 — Understand the Requirements

Consider a project:

**Student Performance Prediction System**

Requirements:

- Students can enter academic information.
- The system predicts academic performance.
- Students can view prediction results.
- Historical information can be stored.

These requirements become the starting point for architecture.

## 3. Step 2 — Identify Major Components

Map each requirement to a component.

| Requirement | Component |
|---|---|
| Enter information | Frontend |
| Receive user input | Backend API |
| Predict performance | ML component |
| Store records | Database |
| Display results | Frontend |

## 4. Step 3 — Define Component Responsibilities

Each component should have a clear responsibility.

### Frontend

Collects user input and displays results.

### Backend

Validates requests, manages application logic and coordinates other components.

### ML Component

Receives prepared input and produces predictions.

### Database

Stores information when persistence is required.

## 5. Step 4 — Define Communication

Determine how components communicate.

Example:

```text
Student
   |
   v
Frontend
   |
   | HTTP Request
   v
Backend API
   |
   | Model Input
   v
ML Model
   |
   | Prediction
   v
Backend API
   |
   | HTTP Response
   v
Frontend
```

## 6. Step 5 — Define Data Requirements

Identify what information the system receives, processes and stores.

Example:

Input:
- Attendance.
- Assignment scores.
- Examination scores.

Output:
- Predicted performance category.
- Prediction confidence, if supported by the model.

Storage:
- User records.
- Input records.
- Prediction history, if required.

## 7. Step 6 — Identify External Dependencies

Examples:
- Third-party APIs.
- External authentication providers.
- Cloud storage.
- Hosted ML models.

For each dependency, identify:
- Purpose.
- Cost.
- Authentication.
- Usage limits.
- Failure handling.
- Alternative options.

## 8. Step 7 — Define Quality Requirements

Consider:

### Performance
How quickly should the system respond?

### Reliability
What should happen when a component fails?

### Security
How will information be protected?

### Maintainability
Can developers understand and modify the system?

### Scalability
Can the architecture accommodate increased demand?

## 9. Step 8 — Validate the Architecture

Check whether every important requirement has a corresponding implementation component.

Example:

| Requirement | Component | Validation |
|---|---|---|
| Input collection | Frontend | UI test |
| Input validation | Backend | API test |
| Prediction | ML model | Model evaluation |
| Record storage | Database | Database test |
| Result display | Frontend | Integration test |

## 10. Architecture Traceability

A good architecture should allow us to trace:

```text
PROBLEM
   ↓
REQUIREMENT
   ↓
COMPONENT
   ↓
IMPLEMENTATION
   ↓
TEST
```

This helps ensure that development remains connected to the original problem.

## 11. Common Mistakes

- Creating components without requirements.
- Forgetting important system responsibilities.
- Using unnecessary services.
- Ignoring external dependencies.
- Designing without considering data flow.
- Failing to connect requirements with tests.

## 12. Practical Template

```text
PROJECT:

CORE PROBLEM:

FUNCTIONAL REQUIREMENTS:

NON-FUNCTIONAL REQUIREMENTS:

MAIN COMPONENTS:

COMPONENT RESPONSIBILITIES:

COMMUNICATION METHODS:

DATA REQUIREMENTS:

EXTERNAL DEPENDENCIES:

SECURITY REQUIREMENTS:

PERFORMANCE REQUIREMENTS:

VALIDATION STRATEGY:
```

## Expected Output

A requirement-to-component mapping that serves as the foundation for detailed architecture.