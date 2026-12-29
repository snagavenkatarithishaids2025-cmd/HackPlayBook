# Prompt and Context Engineering for Software Development

## 1. What Is Prompt Engineering?

Prompt engineering is the process of giving AI clear instructions so that it produces useful results.

A vague prompt often produces vague output.

Example:

Weak prompt:
"Build a website."

Better prompt:
"Create a responsive React landing page for a student project. Include a navigation bar, project introduction, feature cards and a contact section. Use the existing project structure and avoid adding unnecessary dependencies."

## 2. What Is Context Engineering?

Context engineering means providing the information AI needs to understand the task correctly.

Useful context includes:
- Project description.
- Existing folder structure.
- Technology stack.
- Database schema.
- API specifications.
- Coding conventions.
- Relevant source files.
- Error messages.

A good prompt cannot compensate for missing project context.

## 3. A Useful Prompt Structure

Use this structure:

### Role
What kind of assistance is required?

### Context
What is the project about?

### Task
What exactly should AI do?

### Constraints
What should AI avoid?

### Expected Output
What should the final result contain?

### Verification
How should the result be checked?

## 4. Example

**Role:** Act as a backend development assistant.

**Context:** We are developing a student project using FastAPI and PostgreSQL.

**Task:** Create an API endpoint to retrieve all registered users.

**Constraints:**
- Follow the existing folder structure.
- Do not expose passwords.
- Reuse the existing database connection.
- Do not introduce unnecessary dependencies.

**Expected Output:**
- Endpoint implementation.
- Explanation.
- Example request and response.

**Verification:**
- Include relevant test cases.
- Explain how to verify the endpoint.

## 5. Avoid These Prompting Mistakes

- Giving multiple unrelated tasks in one prompt.
- Not mentioning the existing technology stack.
- Asking AI to invent database fields.
- Ignoring project constraints.
- Accepting generated code without testing.
- Repeatedly asking AI to rewrite everything when one component has failed.

## 6. Practical Strategy

Use a cycle:

1. Explain the context.
2. Give one clear task.
3. Review the proposed solution.
4. Implement the change.
5. Test it.
6. Provide feedback.
7. Continue to the next task.

## 7. Core Principle

**Give AI enough context to understand the project, but keep each task specific and manageable.**