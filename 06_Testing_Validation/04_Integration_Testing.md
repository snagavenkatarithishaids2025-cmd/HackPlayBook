# Integration Testing

## 1. What Is Integration Testing?

Integration testing checks whether multiple software components work correctly together.

Individual components may work perfectly but fail when connected.

Example:

A frontend sends a request to a backend, and the backend retrieves information from a database.

Integration testing verifies this communication.

## 2. Why Is It Important?

It helps identify:
- Incorrect API communication.
- Database connection problems.
- Data format mismatches.
- Authentication integration issues.
- Incorrect component interactions.
- Configuration problems.

## 3. Example Architecture

```text
Frontend
   |
   v
Backend API
   |
   v
Database
```

We should test whether:
1. The frontend sends the correct request.
2. The backend receives it.
3. The backend queries the database.
4. The database returns the expected data.
5. The backend sends the correct response.

## 4. Integration Testing Approaches

### Big Bang Integration

Multiple components are connected and tested together.

It can be simple for small projects but makes it harder to isolate the source of a failure.

### Incremental Integration

Components are connected and tested progressively.

This makes integration issues easier to identify.

### Top-Down Integration

Testing begins with higher-level components and progressively incorporates lower-level components.

### Bottom-Up Integration

Testing begins with lower-level components and progressively incorporates higher-level components.

## 5. Useful Tools

- Pytest
- HTTPX
- Testcontainers
- Docker Compose
- Postman

## 6. Example Testing Scenario

Suppose a user submits a registration form.

Test:
- Frontend sends the expected fields.
- Backend validates the fields.
- Database stores the user.
- Backend returns a successful response.
- Frontend displays the correct result.

## 7. Integration Testing Best Practices

- Test real component interactions where practical.
- Use a separate test database.
- Control external dependencies.
- Verify both successful and failed interactions.
- Check data consistency.
- Clean up test data.

## 8. Core Principle

A collection of working components does not automatically make a working system. Test their interactions.