# Feature Prioritization

## 1. Purpose

Feature prioritization determines which features should be developed first based on their value, importance, cost and feasibility.

It prevents teams from spending limited hackathon time on unnecessary functionality.

## 2. Feature Categories

### Core Features

Directly address the main problem.

### Supporting Features

Improve the usability or reliability of core functionality.

### Advanced Features

Provide additional capabilities but are not essential to the initial solution.

### Future Features

Potential improvements outside the current development scope.

## 3. MoSCoW Prioritization

| Priority | Description |
|---|---|
| Must Have | Essential for the solution to work |
| Should Have | Important improvement |
| Could Have | Optional enhancement |
| Won't Have | Excluded from current scope |

## 4. Impact vs Effort Matrix

Evaluate features using two dimensions:

- Impact: Expected contribution to solving the problem.
- Effort: Time, resources and complexity required.

| Category | Recommended Action |
|---|---|
| High impact, low effort | Prioritize |
| High impact, high effort | Plan carefully |
| Low impact, low effort | Add if time permits |
| Low impact, high effort | Deprioritize |

## 5. Weighted Feature Scoring

Score each feature from 1 to 5.

Suggested weights:

| Criterion | Weight |
|---|---:|
| User impact | 35% |
| Problem relevance | 30% |
| Feasibility | 20% |
| Differentiation | 15% |

Formula:

```text
Feature Score =
(User Impact × 0.35)
+ (Problem Relevance × 0.30)
+ (Feasibility × 0.20)
+ (Differentiation × 0.15)
```

This score supports discussion; it should not override mandatory requirements or critical constraints.

## 6. MVP Definition

An MVP is the smallest functional version of the product that demonstrates its central value.

A good MVP should:
- Address the core problem.
- Include essential functionality.
- Produce a meaningful output.
- Be testable.
- Be demonstrable.
- Avoid unnecessary complexity.

## 7. Example

Project: Intelligent student assistance platform.

| Feature | Priority |
|---|---|
| User input | Must Have |
| Basic recommendation | Must Have |
| Result display | Must Have |
| User history | Should Have |
| Advanced analytics | Could Have |
| Multi-language interface | Could Have |
| Complex personalization | Future |

## 8. Feature Dependency Analysis

Some features depend on others.

Example:

```text
Data Collection
      ↓
Data Processing
      ↓
Model Prediction
      ↓
Result Display
      ↓
Analytics Dashboard
```

Prioritize foundational dependencies before advanced features.

## 9. Scope Control

During development, new feature ideas should be evaluated against:

- Remaining time.
- Current implementation status.
- Existing bugs.
- Integration complexity.
- Demonstration requirements.

Do not continuously expand the project scope.

## 10. Feature Prioritization Template

```text
FEATURE:

PROBLEM ADDRESSED:

EXPECTED USER VALUE:

IMPACT SCORE:

EFFORT SCORE:

DEPENDENCIES:

PRIORITY:

IMPLEMENTATION TIME:

ACCEPTANCE CRITERIA:

FINAL DECISION:
```

## 11. Expected Output

A prioritized feature backlog with a clearly defined MVP and a list of future enhancements.