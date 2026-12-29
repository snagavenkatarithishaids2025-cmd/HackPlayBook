# Testing Fundamentals

## 1. What Is Software Testing?

Software testing is the process of checking whether an application works according to its requirements.

It helps identify defects, incorrect behaviour and unexpected failures.

Example:

Suppose we build a student registration application.

We should verify:
- Can students register?
- Does the application accept valid information?
- Does it reject invalid information?
- Does it prevent duplicate accounts?
- Is the information stored correctly?

These checks are part of software testing.

## 2. Why Is Testing Important?

Testing helps developers:

- Identify bugs.
- Improve software quality.
- Verify requirements.
- Prevent unexpected failures.
- Improve security.
- Ensure different components work together.
- Build confidence before deployment.

## 3. Error, Defect and Failure

These terms are related but different.

**Error:** A human mistake made during development.

**Defect (Bug):** A problem in the software caused by an error.

**Failure:** When the application behaves incorrectly during execution.

Example:

A developer writes an incorrect calculation formula.

- The incorrect formula is a defect.
- The developer's mistake is an error.
- The wrong result displayed by the application is a failure.

## 4. Types of Software Testing

### Functional Testing

Checks whether application features work correctly.

Example: Testing whether a login feature accepts valid credentials.

### Non-Functional Testing

Checks qualities such as:
- Performance.
- Reliability.
- Security.
- Usability.
- Compatibility.

### Manual Testing

A person interacts with the application and checks its behaviour.

### Automated Testing

Software tools execute predefined tests and compare actual results with expected results.

## 5. Testing Levels

| Level | Purpose |
|---|---|
| Unit Testing | Tests individual functions or components |
| Integration Testing | Tests communication between components |
| System Testing | Tests the complete application |
| Acceptance Testing | Checks whether requirements are satisfied |

## 6. Verification vs Validation

**Verification:** Are we building the product correctly according to its specifications?

**Validation:** Are we building the correct product for the user's actual needs?

Example:

A registration form may technically follow its specification, but if users cannot understand how to use it, the product may still fail to satisfy their needs.

## 7. Testing Terminology

- Test case: A specific condition to test.
- Test input: Data supplied during testing.
- Expected result: The correct output.
- Actual result: The observed output.
- Test suite: A collection of test cases.
- Test report: A record of testing results.
- Test coverage: How much of the relevant code or functionality is exercised by tests.

## 8. Core Principle

Testing is not just about finding bugs. It is about establishing confidence that the software behaves as expected.