# Debugging Software with AI

## 1. What Is Debugging?

Debugging is the process of identifying, understanding and fixing errors in software.

An error may occur because of:
- Incorrect logic.
- Invalid input.
- Missing dependencies.
- Configuration problems.
- Database failures.
- API communication issues.
- Unexpected application states.

## 2. Common Error Categories

### Syntax errors
The code does not follow the language's syntax rules.

### Runtime errors
The program encounters an error while executing.

### Logical errors
The program runs but produces an incorrect result.

### Integration errors
Different components fail to communicate correctly.

### Environment errors
The application behaves differently because of configuration or dependency differences.

## 3. AI-Assisted Debugging Workflow

1. Reproduce the error.
2. Collect the complete error message.
3. Identify the affected component.
4. Inspect relevant source code.
5. Ask AI to explain possible causes.
6. Verify the likely root cause.
7. Apply a focused correction.
8. Run the same test again.
9. Check whether other functionality still works.

## 4. Information to Give AI

Provide:
- Error message.
- Relevant source code.
- Expected behaviour.
- Actual behaviour.
- Steps to reproduce.
- Technology versions when relevant.

Avoid sharing passwords, API keys or private user data.

## 5. Example Prompt

"My FastAPI endpoint returns an unexpected HTTP 500 error. The expected behaviour is to return the user's profile. Here is the relevant endpoint and the traceback. Identify the likely root cause, explain it, and suggest the smallest safe correction."

## 6. Important Debugging Rule

Do not apply random fixes until the error disappears.

Understand the root cause so the same issue does not return elsewhere.

## 7. Core Principle

**Fix the cause of the problem, not just its visible symptom.**