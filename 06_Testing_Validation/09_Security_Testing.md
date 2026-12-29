# Security Testing

## 1. What Is Security Testing?

Security testing identifies weaknesses that may allow unauthorised access, data exposure or misuse of an application.

It evaluates whether security controls work as intended.

## 2. Important Security Areas

### Authentication Testing

Checks whether users are correctly identified.

### Authorisation Testing

Checks whether users can access only the resources they are permitted to access.

### Input Validation Testing

Checks whether invalid or unexpected input is handled safely.

### Session Testing

Checks how user sessions are created, maintained and terminated.

### Data Protection Testing

Checks whether sensitive information is appropriately protected.

## 3. Common Web Application Security Risks

### Injection

Untrusted input is interpreted as part of a command or query.

### Broken Access Control

Users can access resources they should not be allowed to access.

### Authentication Weaknesses

Authentication mechanisms fail to protect accounts appropriately.

### Security Misconfiguration

Incorrect application or server settings create security weaknesses.

### Sensitive Data Exposure

Private information is exposed through application responses, logs or storage.

## 4. Useful Security Testing Tools

- OWASP ZAP
- Burp Suite
- Semgrep
- Bandit
- Trivy
- Dependabot

Use tools appropriate to your application and only test systems you are authorised to assess.

## 5. Security Testing Checklist

- [ ] Authentication verified.
- [ ] Authorisation verified.
- [ ] Input validation checked.
- [ ] Sensitive information protected.
- [ ] Error responses reviewed.
- [ ] Dependencies checked.
- [ ] Secrets excluded from source control.
- [ ] HTTPS configured where required.
- [ ] Security-related logs reviewed.

## 6. Security Testing vs Functional Testing

Functional testing asks:

"Does the feature work?"

Security testing asks:

"Does the feature remain protected against unauthorised or unsafe use?"

Both are necessary.

## 7. Core Principle

Security must be tested as part of software quality, not added as an afterthought.