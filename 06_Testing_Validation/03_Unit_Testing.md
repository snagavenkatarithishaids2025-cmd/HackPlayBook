# Unit Testing

## 1. What Is Unit Testing?

Unit testing checks individual, small parts of a software application.

A unit is usually a function, method or isolated component.

Example:

Consider a function that calculates the total price of products.

We can test the function independently without running the entire application.

## 2. Why Use Unit Testing?

- Finds defects early.
- Makes debugging easier.
- Verifies individual functions.
- Reduces regression risks.
- Improves code maintainability.

## 3. Example

Consider this Python function:

```python
def add(a, b):
    return a + b
```

Expected behaviour:

| Input | Expected Output |
|---|---|
| 2, 3 | 5 |
| 0, 5 | 5 |
| -2, 2 | 0 |

A unit test checks whether the function produces these results.

## 4. Testing Frameworks

### Python

- Pytest
- Unittest

### JavaScript and TypeScript

- Jest
- Vitest

### Java

- JUnit

## 5. Pytest Example

```python
def add(a, b):
    return a + b


def test_add():
    assert add(2, 3) == 5
```

Run:

```bash
pytest
```

Pytest executes the test and reports whether the assertion passed.

## 6. Important Unit Testing Concepts

### Assertions

An assertion checks whether an actual result matches an expected condition.

### Fixtures

Fixtures provide reusable test data or setup.

### Mocking

Mocking replaces a real dependency with a controlled substitute during testing.

Example: Replacing an external API call with a mock response.

### Parameterised Testing

Runs the same test with multiple input combinations.

## 7. What Should Be Unit Tested?

- Mathematical calculations.
- Data transformation functions.
- Input validation.
- Business logic.
- Utility functions.
- Independent ML preprocessing functions.

## 8. Unit Testing Best Practices

- Test one behaviour at a time.
- Use clear test names.
- Include normal and invalid inputs.
- Avoid unnecessary dependencies.
- Keep tests repeatable.
- Do not depend on external services unnecessarily.

## 9. Core Principle

Test small components independently before testing the complete application.