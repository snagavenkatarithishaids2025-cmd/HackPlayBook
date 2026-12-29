# AI-Assisted Software Implementation

## 1. What Is Implementation?

Implementation is the process of converting a software design into working code.

AI can accelerate implementation by generating code, explaining libraries and helping developers integrate components.

## 2. Recommended Implementation Workflow

### Step 1: Understand the task

Read the requirement and acceptance criteria.

### Step 2: Identify the affected files

Determine which existing files need modification and whether new files are necessary.

### Step 3: Decide the implementation approach

Review the expected behaviour and dependencies before generating code.

### Step 4: Generate or modify code

Use AI to implement the specific task.

### Step 5: Review the changes

Check whether the code follows the architecture and project conventions.

### Step 6: Run the application

Verify that the new implementation works with the existing system.

### Step 7: Test the feature

Test normal inputs, invalid inputs and edge cases.

### Step 8: Integrate

Confirm that the feature works with the rest of the application.

## 3. Working with Existing Code

When using AI on an existing project:

- Preserve working functionality.
- Follow established naming conventions.
- Reuse existing utilities.
- Avoid unnecessary dependencies.
- Keep changes focused.
- Explain important architectural changes.

## 4. Parallel Development

Different team members can work on separate components.

Example:

| Team Member | Responsibility |
|---|---|
| Member 1 | Frontend |
| Member 2 | Backend |
| Member 3 | AI/ML integration |
| Member 4 | Database and integration |

Before parallel development, define API contracts and component responsibilities.

## 5. Common Mistakes

- Generating the entire project in one prompt.
- Accepting large code changes without review.
- Allowing multiple people to modify the same files without coordination.
- Ignoring integration requirements.
- Replacing working components unnecessarily.

## 6. Core Principle

**Implement one well-defined feature at a time, then verify it before moving forward.**