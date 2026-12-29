# Problem Solving Strategy

## 1. Purpose

This document converts all findings from Problem Intelligence into an actionable execution strategy.

It acts as the bridge between understanding the problem and designing the system.

## 2. Strategy Development

The strategy should combine:

- Problem statement analysis.
- Requirement extraction.
- Domain research.
- Problem decomposition.
- Feasibility assessment.
- Existing solution research.
- Feature prioritization.
- Innovation strategy.

## 3. Define the Final Problem

Write a concise problem definition containing:

1. Target users.
2. Central problem.
3. Root cause.
4. Current limitations.
5. Desired improvement.

The definition should be understandable without requiring the reader to study the entire original problem statement.

## 4. Define the Proposed Solution

Describe:

- What the system will do.
- Who will use it.
- How it will work.
- What technology categories it may require.
- What output it will produce.
- How success will be evaluated.

Do not finalize the technology stack before the architecture stage.

## 5. Define the MVP

Identify the minimum set of features required to demonstrate the core solution.

Separate:

- Essential features.
- Supporting features.
- Optional enhancements.
- Future improvements.

## 6. Execution Roadmap

A sample 24-hour hackathon roadmap:

| Phase | Suggested Time | Activity |
|---|---:|---|
| Problem analysis | 2 hours | Understand and validate requirements |
| Research and planning | 2 hours | Domain, datasets and solution research |
| Architecture | 2 hours | Design components and interfaces |
| Core development | 8 hours | Build essential functionality |
| Integration | 3 hours | Connect system components |
| Testing | 3 hours | Validate functionality and reliability |
| Deployment | 2 hours | Prepare working demonstration |
| Presentation | 2 hours | Prepare pitch and demo |

Adjust the allocation according to the actual event duration and problem complexity.

## 7. Team Responsibilities

Assign ownership for:

- Problem research.
- Dataset research.
- Architecture.
- Frontend.
- Backend.
- AI/ML.
- Integration.
- Testing.
- Deployment.
- Presentation.

For small teams, responsibilities can be combined.

Every critical component should have a clear owner.

## 8. Success Metrics

Define measurable criteria.

Examples:

### Functional Metrics
- Required workflows operate correctly.
- API endpoints return expected results.
- Important features are demonstrated.

### Performance Metrics
- Response time.
- Processing time.
- Throughput.

### Model Metrics
Depending on the problem:
- Accuracy.
- Precision.
- Recall.
- F1-score.
- MAE.
- RMSE.

Select metrics appropriate to the task. Do not report model metrics without a suitable evaluation dataset and methodology.

### User Metrics
- Task completion rate.
- User feedback.
- Accessibility.
- Ease of use.

## 9. Risk and Contingency Planning

For every major risk, define a fallback.

Example:

| Risk | Primary Plan | Fallback |
|---|---|---|
| External API unavailable | Use live API | Use validated sample data |
| Model performance poor | Improve baseline | Demonstrate limitations honestly |
| Deployment failure | Cloud deployment | Local demonstration |
| Dataset unavailable | Primary dataset | Verified alternative |

Fallbacks should preserve the integrity of the demonstration. Never present simulated results as live results.

## 10. Final Problem Intelligence Report

Before moving to architecture, prepare this report:

```text
PROJECT TITLE:

1. PROBLEM DEFINITION:

2. TARGET USERS:

3. ROOT CAUSES:

4. EXPECTED IMPACT:

5. FUNCTIONAL REQUIREMENTS:

6. NON-FUNCTIONAL REQUIREMENTS:

7. DOMAIN RESEARCH FINDINGS:

8. PROBLEM DECOMPOSITION:

9. FEASIBILITY ASSESSMENT:

10. EXISTING SOLUTIONS:

11. IDENTIFIED GAPS:

12. MVP FEATURES:

13. ADVANCED FEATURES:

14. DIFFERENTIATION STRATEGY:

15. PROPOSED SOLUTION:

16. SUCCESS METRICS:

17. MAJOR RISKS:

18. FALLBACK STRATEGIES:

19. TEAM RESPONSIBILITIES:

20. EXECUTION ROADMAP:
```

## 11. Handoff to System Architecture

The Problem Intelligence module is complete when the team has a sufficiently clear and validated project definition.

Pass the following to Module 04 — System Architecture:

- Final problem definition.
- Requirements specification.
- Component breakdown.
- Data requirements.
- External integration needs.
- MVP scope.
- Quality expectations.
- Constraints.
- Risks.
- Success metrics.

The architecture module will use these inputs to design the technical structure of the solution.

## 12. Final Principle

Do not start with:

"What technology should we use?"

Start with:

"What exactly needs to be solved, and what is the simplest reliable way to solve it?"

The technology should support the solution—not define the problem.