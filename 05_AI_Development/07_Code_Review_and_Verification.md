# Code Review and Verification of AI-Generated Code

## 1. What Is Code Review?

Code review is the process of examining source code to identify problems before accepting it into the project.

AI-generated code must undergo the same review process as manually written code.

## 2. What Should Be Reviewed?

### Correctness
Does the code implement the required behaviour?

### Readability
Can another developer understand it?

### Maintainability
Can the code be modified easily later?

### Security
Does it expose sensitive information or introduce vulnerabilities?

### Performance
Does it perform reasonably for the expected workload?

### Compatibility
Does it work with the existing application?

## 3. Verification Methods

Use multiple methods:

- Read the generated code.
- Run the application.
- Execute automated tests.
- Test API endpoints.
- Check logs.
- Validate database operations.
- Review dependency changes.

AI explanations are not proof that the implementation works.

## 4. Review AI-Generated Changes

Ask:
1. What files changed?
2. Why were they changed?
3. Were any dependencies added?
4. Were existing functions modified?
5. Are error cases handled?
6. Are tests included?
7. Could the changes break another component?

## 5. Useful Tools

- Git diff — inspect code changes.
- GitHub Pull Requests — review proposed changes.
- Ruff — Python linting and formatting.
- ESLint — JavaScript and TypeScript linting.
- SonarQube — code quality analysis.
- Semgrep — static code analysis.

## 6. Example Review Prompt

"Review the following implementation against the stated requirements. Identify logical errors, security concerns, missing edge cases and maintainability issues. Do not rewrite the code immediately. Explain each issue and suggest a correction."

## 7. Core Principle

**Generated code is a proposal, not a verified solution.**