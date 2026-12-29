# Security and Responsible AI Coding

## 1. Why Security Matters

AI-generated code can introduce security problems just like manually written code.

A working application is not necessarily a secure application.

## 2. Important Security Practices

### Protect Secrets

Never expose:
- API keys.
- Database passwords.
- Authentication secrets.
- Private access tokens.

Store secrets in environment variables or an appropriate secrets manager.

### Validate Inputs

Do not blindly trust user input.

Validate:
- Data types.
- Required fields.
- Input formats.
- Allowed values.
- Input lengths.

### Apply Access Control

Users should only access resources they are authorised to access.

### Protect Database Operations

Use parameterised queries or safe ORM methods to reduce SQL injection risks.

### Handle Errors Safely

Do not expose internal stack traces, secrets or database details to end users.

## 3. AI-Specific Risks

### Incorrect code
AI may generate code that appears correct but contains defects.

### Insecure suggestions
AI may suggest unsafe authentication or data-handling practices.

### Dependency risks
AI may recommend outdated or vulnerable packages.

### Data exposure
Providing confidential project information to an AI service may create privacy risks.

### Licence concerns
Generated code and suggested dependencies should be checked for applicable licensing requirements.

## 4. Responsible AI Development

- Verify important technical claims.
- Review generated code.
- Protect confidential information.
- Respect software licences.
- Avoid collecting unnecessary personal data.
- Disclose AI involvement when required.
- Keep humans responsible for important decisions.

## 5. Security Review Checklist

Before accepting AI-generated code:

- Are secrets protected?
- Is user input validated?
- Is authentication implemented correctly?
- Are permissions checked?
- Are errors handled safely?
- Are dependencies trustworthy?
- Is sensitive data protected?
- Have relevant security tests been performed?

## 6. Useful Security Tools

- OWASP ZAP
- Semgrep
- Bandit
- Trivy
- Dependabot

Use tools appropriate to the technology and project.

## 7. Core Principle

**AI can help write secure software, but security must be deliberately reviewed and tested.**