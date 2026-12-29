# Architecture Decision Records (ADR)

## 1. What is an ADR?

ADR stands for Architecture Decision Record.

It is a short document that records an important technical decision made during software development.

It explains:
- What decision was made.
- Why it was made.
- What alternatives were considered.
- What consequences the decision creates.

## 2. Why Are ADRs Important?

During development, teams make many technical decisions.

Examples:
- Why was FastAPI selected?
- Why are we using PostgreSQL?
- Why did we choose a monolithic architecture?
- Why are we using a particular AI model?

Without documentation, the reasoning behind these decisions can be forgotten.

ADRs preserve that reasoning.

## 3. When Should We Create an ADR?

Create an ADR when a decision:

- Significantly affects system architecture.
- Introduces an important dependency.
- Affects security.
- Changes data storage.
- Affects deployment.
- Is difficult or expensive to reverse.

Not every small coding decision needs an ADR.

## 4. Standard ADR Structure

### Title

A short description of the decision.

### Status

Examples:
- Proposed.
- Accepted.
- Rejected.
- Superseded.

### Context

What problem or requirement led to the decision?

### Decision

What did the team decide?

### Alternatives

What other approaches were considered?

### Consequences

What benefits, disadvantages or trade-offs result?

## 5. Example ADR

```text
ADR-001: Select Backend Framework

STATUS:
Accepted

CONTEXT:
The project requires a backend API
for handling user requests and
integrating a machine learning model.

DECISION:
Use FastAPI.

ALTERNATIVES:
- Flask
- Django
- Express.js

REASONS:
- Python ecosystem integration.
- Automatic API documentation.
- Type-based request validation.
- Suitable for the project scope.

CONSEQUENCES:

Positive:
- Easier integration with Python ML tools.
- Automatic OpenAPI documentation.

Negative:
- Team members must understand
  asynchronous programming where used.
- Deployment still requires configuration.
```

## 6. ADR Numbering

Use sequential numbering.

```text
docs/
└── architecture/
    └── decisions/
        ├── ADR-001-backend-framework.md
        ├── ADR-002-database-selection.md
        ├── ADR-003-architecture-pattern.md
        └── ADR-004-deployment-platform.md
```

## 7. Reconsidering Decisions

Architecture decisions can change.

When a previous decision becomes unsuitable:

1. Record the new context.
2. Evaluate alternatives.
3. Document the new decision.
4. Mark the previous ADR as superseded.
5. Explain why the change occurred.

Do not silently change important architecture decisions without documenting the reason.

## 8. Decision Evaluation

Consider:

- Technical suitability.
- Development effort.
- Cost.
- Reliability.
- Security.
- Maintainability.
- Compatibility.
- Team capability.

## 9. Common Mistakes

- Recording only the final decision.
- Ignoring alternatives.
- Not explaining trade-offs.
- Treating every small implementation choice as an architectural decision.
- Failing to update outdated decisions.

## 10. Expected Output

A traceable record of important architecture decisions and their reasoning.