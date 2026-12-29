# CI/CD Fundamentals

## 1. What Is CI/CD?

CI/CD refers to practices that automate parts of software building, testing, and delivery.

CI means Continuous Integration.

CD can mean Continuous Delivery or Continuous Deployment.

## 2. Continuous Integration (CI)

Continuous Integration involves frequently combining code changes into a shared repository and automatically checking them.

Typical activities:
- Checking code.
- Installing dependencies.
- Running tests.
- Building the application.

## 3. Continuous Delivery

Continuous Delivery keeps software ready for release after automated checks.

A release may still require manual approval.

## 4. Continuous Deployment

Continuous Deployment automatically releases changes that successfully pass the required pipeline checks.

## 5. Example CI/CD Workflow

```text
Developer writes code
        |
        v
Pushes to GitHub
        |
        v
Automated workflow starts
        |
        v
Install dependencies
        |
        v
Run tests
        |
        v
Build application
        |
        v
Deploy (if configured)
```

## 6. Common CI/CD Tools

- GitHub Actions
- GitLab CI/CD
- Jenkins
- CircleCI

## 7. GitHub Actions

GitHub Actions allows developers to automate repository workflows.

Workflow files are usually stored in:

`.github/workflows/`

Example workflow:

```yaml
name: Python Checks

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        run: |
          pytest
```

This example assumes that the project has a `requirements.txt` and tests configured for pytest.

## 8. Benefits

- Detects errors earlier.
- Reduces repetitive manual work.
- Improves development consistency.
- Helps teams collaborate.
- Makes releases more predictable.

## 9. Best Practices

- Run tests before deployment.
- Keep workflow files organised.
- Protect deployment credentials.
- Review failed workflow logs.
- Avoid deploying untested changes.

## Final Takeaway

CI/CD automates important development and release tasks, helping teams deliver software more consistently.