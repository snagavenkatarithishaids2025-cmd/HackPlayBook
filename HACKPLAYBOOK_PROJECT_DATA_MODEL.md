# 4.1 Project Data Model

## 1. Overview

The Project Data Model defines how HackPlayBook organises information belonging to an individual hackathon project.

Every project will have a common structure shared by all eight intelligence modules.

## 2. Project Structure

Each project will contain the following major sections:

1. Basic Information
2. Hackathon Information
3. Problem Definition
4. Requirements
5. Dataset Intelligence
6. Tool Intelligence
7. System Architecture
8. AI Development
9. Testing and Validation
10. Deployment
11. Presentation
12. Progress Tracking

## 3. Main Project Object

Each project will contain:

| Field | Type | Description |
|---|---|---|
| id | String | Unique project identifier |
| name | String | Project name |
| description | String | Project description |
| hackathonName | String | Associated hackathon |
| mode | String | Individual or Team |
| status | String | Current project status |
| problemStatement | Object | Problem-related information |
| requirements | Array | Project requirements |
| createdAt | String | Creation timestamp |
| updatedAt | String | Last modification timestamp |

## 4. Module Data

Each module will maintain its own information.

### Problem Intelligence
- Original problem statement.
- Problem summary.
- Identified challenges.
- Expected outcomes.
- Constraints.

### Dataset Intelligence
- Dataset name.
- Dataset source.
- Dataset description.
- Format.
- Licence information.
- Evaluation results.

### Tool Intelligence
- Tool name.
- Category.
- Purpose.
- Documentation reference.
- Pricing information.
- Selection status.

### Architecture Builder
- Architecture description.
- Components.
- Technology choices.
- Data flow.
- Architecture decisions.

### AI Development Assistant
- Development plan.
- Component breakdown.
- Code suggestions.
- Debugging notes.
- Development progress.

### Testing Intelligence
- Test cases.
- Validation criteria.
- Testing results.
- Identified issues.

### Deployment Assistant
- Deployment platform.
- Deployment requirements.
- Configuration notes.
- Deployment status.

### Presentation Assistant
- Project summary.
- Problem and solution explanation.
- Key features.
- Demo flow.
- Presentation materials.

## 5. Module Output Structure

Every module output should follow a common structure.

| Field | Type | Description |
|---|---|---|
| id | String | Unique output identifier |
| projectId | String | Associated project |
| moduleId | String | Source module |
| title | String | Output title |
| content | Object | Actual output |
| source | String | User, AI or External |
| createdAt | String | Creation timestamp |
| updatedAt | String | Last update timestamp |

## 6. Project Progress

Each project should track progress independently across all eight modules.

Possible statuses:

- Not Started
- In Progress
- Completed
- Skipped

Progress information should include the module identifier, status and last updated timestamp.

Skipping a module should not prevent users from accessing other modules.

## 7. Project Relationships

```text
PROJECT
  |
  |--- BASIC INFORMATION
  |
  |--- PROBLEM INTELLIGENCE
  |
  |--- DATASET INTELLIGENCE
  |
  |--- TOOL INTELLIGENCE
  |
  |--- ARCHITECTURE BUILDER
  |
  |--- AI DEVELOPMENT
  |
  |--- TESTING
  |
  |--- DEPLOYMENT
  |
  |--- PRESENTATION
  |
  |--- PROGRESS
```

## 8. Data Management Rules

- Every project must have a unique ID.
- Every module output must reference its project.
- Module identifiers must follow predefined naming conventions.
- Required fields must be validated.
- Timestamps must use a consistent format.
- Users must be able to update existing project information.
- Deleting a project must handle its associated artifacts and progress records.
- Import and export must preserve project relationships.

## 9. Future Extensions

The data model should eventually support:

- Team member information.
- Task assignments.
- Project version history.
- Collaboration information.
- AI conversation history.
- Advanced analytics.

These features are not mandatory for the initial MVP.

## 10. Architecture Decision

HackPlayBook will use one common project structure containing independent module data.

This ensures that all intelligence modules work with the same project while maintaining separation between their individual outputs.