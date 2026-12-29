# Test Strategy and Planning

## 1. What Is a Test Strategy?

A test strategy defines how a software application will be tested.

It identifies:
- What needs testing.
- Which testing methods will be used.
- What tools are required.
- Who is responsible.
- What conditions indicate success.

## 2. Why Plan Testing?

Without planning, teams may:
- Forget important features.
- Test only normal scenarios.
- Ignore edge cases.
- Duplicate testing work.
- Run out of time before completing verification.

## 3. Identify Testing Scope

First, identify the features that need testing.

Example: E-commerce application.

| Feature | Testing Requirement |
|---|---|
| Registration | Validate user information |
| Login | Verify authentication |
| Product search | Check search results |
| Cart | Verify item operations |
| Payment integration | Verify payment workflow |
| Order history | Check stored order information |

## 4. Test Case Design

A test case should contain:

1. Test Case ID.
2. Feature name.
3. Test description.
4. Preconditions.
5. Input data.
6. Testing steps.
7. Expected result.
8. Actual result.
9. Status.

### Example

**Test Case ID:** TC001

**Feature:** User Login

**Precondition:** User account exists.

**Input:** Valid registered credentials.

**Steps:**
1. Open the login page.
2. Enter credentials.
3. Select Login.

**Expected Result:** User should access the application.

**Status:** Pass or Fail.

## 5. Positive and Negative Testing

### Positive Testing

Checks whether valid inputs produce expected results.

Example: Registering with valid details.

### Negative Testing

Checks whether invalid inputs are handled correctly.

Example:
- Empty email.
- Invalid email format.
- Missing password.
- Incorrect credentials.

Both are necessary.

## 6. Edge Case Testing

Edge cases are unusual or boundary conditions that may expose defects.

Examples:
- Empty input.
- Very long text.
- Zero values.
- Maximum permitted values.
- Special characters.
- Repeated requests.
- Missing database records.

## 7. Risk-Based Testing

Not every feature has equal importance.

Prioritise features based on:

- Impact if the feature fails.
- Likelihood of failure.
- Number of users affected.
- Importance to the main application workflow.

Example:

For an online payment application, payment correctness should receive more attention than a decorative animation.

## 8. Test Planning Template

| Item | Description |
|---|---|
| Project | Application name |
| Testing scope | Features being tested |
| Testing types | Unit, integration, system, etc. |
| Tools | Testing tools |
| Responsibilities | Team members |
| Test environment | Local or deployed |
| Risks | Possible testing limitations |
| Completion criteria | Conditions for acceptance |

## 9. Core Principle

Plan testing around application requirements and risks, not just around the tools available.