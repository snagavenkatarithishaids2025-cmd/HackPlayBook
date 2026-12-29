# System Architecture Fundamentals

## 1. What is System Architecture?

Imagine building a house.

Before construction, we need to decide:
- Where the rooms will be.
- Where the electrical connections will go.
- Where the water supply will enter.
- How different sections will connect.

Software development follows a similar idea.

Before writing code, we decide how different parts of the application will be organized and connected.

This is called **System Architecture**.

### Simple Definition

System Architecture describes the major components of a software system, their responsibilities and how they interact.

## 2. What is a Software System?

A software system is a collection of components working together to perform a task.

Example: An online shopping application.

It may contain:

1. Frontend — What the customer sees.
2. Backend — Handles application logic.
3. Database — Stores information.
4. Payment service — Processes payments.
5. Authentication — Manages user identity.

All these components work together to provide the shopping experience.

## 3. Main Components of a Software System

### 3.1 Frontend

The frontend is the part users interact with.

Examples:
- Login page.
- Dashboard.
- Forms.
- Buttons.
- Charts.
- Navigation menus.

Common technologies:
- HTML
- CSS
- JavaScript
- React
- Angular
- Vue

### 3.2 Backend

The backend handles the application's internal operations.

Examples:
- Processing user requests.
- Validating information.
- Applying business rules.
- Communicating with databases.
- Calling external APIs.
- Generating results.

Common technologies:
- Python
- FastAPI
- Django
- Node.js
- Express
- Java Spring Boot

### 3.3 Database

A database stores information so that the application can retrieve and update it.

Examples:
- User accounts.
- Product information.
- Transaction records.
- Prediction history.

Common technologies:
- PostgreSQL
- MySQL
- MongoDB
- SQLite

### 3.4 External Services

An application may depend on services developed by other organizations.

Examples:
- Maps APIs.
- Weather APIs.
- Payment services.
- Email services.
- AI model APIs.

### 3.5 AI/ML Components

When a project requires intelligent predictions or classification, it may include machine learning models.

Examples:
- Image classification.
- Recommendation systems.
- Forecasting.
- Natural language processing.

Not every project needs AI/ML.

## 4. How Components Communicate

Consider a student performance prediction application.

The process might look like this:

```text
        STUDENT
           |
           v
       FRONTEND
           |
           v
       BACKEND
           |
           v
      ML MODEL
           |
           v
       DATABASE
           |
           v
       BACKEND
           |
           v
       FRONTEND
           |
           v
      PREDICTION
```

The frontend sends information to the backend.

The backend processes the request and interacts with the required components.

The result is returned to the frontend.

This interaction is part of system architecture.

## 5. What is a Component?

A component is an identifiable part of a system with a specific responsibility.

Example:

In a food delivery application:

| Component | Responsibility |
|---|---|
| User Management | Manage user accounts |
| Restaurant Management | Store restaurant information |
| Order Management | Handle orders |
| Payment | Handle payment operations |
| Delivery Tracking | Track delivery progress |

Each component should have a clear purpose.

## 6. Separation of Concerns

Separation of concerns means dividing responsibilities instead of putting everything into one place.

For example:

Avoid placing database operations, authentication, prediction logic and UI rendering inside one enormous file.

Instead, organize them into suitable modules.

Benefits:
- Easier debugging.
- Easier testing.
- Better readability.
- Easier maintenance.

## 7. What is Coupling?

Coupling describes how strongly components depend on one another.

High coupling means changing one component may require changes in several others.

Low coupling means components can be changed more independently.

Good architecture generally aims to reduce unnecessary coupling.

## 8. What is Cohesion?

Cohesion describes how closely related the responsibilities inside a component are.

High cohesion means a component focuses on a clear purpose.

Example:

An authentication module should handle authentication-related responsibilities rather than unrelated report generation.

## 9. Architecture vs Design vs Implementation

These terms are related but different.

| Term | Meaning |
|---|---|
| Architecture | Overall system structure |
| Design | Detailed structure of components |
| Implementation | Actual code development |

Example:

- Architecture: Use a frontend, backend and database.
- Design: Define backend modules and API endpoints.
- Implementation: Write the React and Python code.

## 10. When Should Architecture Be Created?

Architecture should be considered before major implementation begins.

However, it is not necessary to design every tiny detail in advance.

Start with the important decisions and refine the architecture as the project develops.

## 11. Common Mistakes

- Starting development without understanding requirements.
- Mixing unrelated responsibilities.
- Creating unnecessary components.
- Selecting technologies before understanding the problem.
- Ignoring error handling.
- Designing for millions of users when the project only needs a small prototype.

## 12. Practical Checklist

- [ ] Main components identified.
- [ ] Component responsibilities defined.
- [ ] Communication methods identified.
- [ ] Data storage requirements understood.
- [ ] External services identified.
- [ ] Security considered.
- [ ] Unnecessary complexity avoided.

## Expected Output

A high-level understanding of the system and its major components.