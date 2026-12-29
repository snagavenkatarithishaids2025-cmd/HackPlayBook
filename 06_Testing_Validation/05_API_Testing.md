# API Testing

## 1. What Is API Testing?

API testing verifies whether an Application Programming Interface behaves according to its specification.

It checks requests, responses, status codes, data formats and error handling.

## 2. Why Is API Testing Important?

APIs connect different application components.

A defect in an API can affect:
- Frontend functionality.
- Database operations.
- External integrations.
- Authentication.
- AI model communication.

## 3. What Should Be Tested?

### HTTP Methods

- GET: Retrieve information.
- POST: Create or submit information.
- PUT: Replace a resource.
- PATCH: Partially update a resource.
- DELETE: Remove a resource.

### Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthenticated |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

### Request Validation

Check:
- Required fields.
- Data types.
- Input formats.
- Authentication.
- Request size limits where relevant.

### Response Validation

Check:
- Status code.
- Response structure.
- Expected data.
- Error messages.
- Sensitive information exposure.

## 4. API Testing Tools

### Postman

Used to create, send and test API requests.

### Bruno

An API client that supports storing API collections in files.

### HTTPX

A Python HTTP client that can also be used for automated API testing.

### Swagger UI

Allows developers to explore and interact with documented APIs.

### REST Assured

A Java library for testing REST APIs.

## 5. Example API Test

Endpoint:

```text
GET /api/users/1
```

Test:
1. Send a GET request.
2. Check the status code.
3. Verify the response is JSON.
4. Check the expected user fields.
5. Verify that sensitive fields are not exposed.

## 6. Negative API Testing

Test:
- Invalid resource IDs.
- Missing parameters.
- Incorrect data types.
- Invalid authentication.
- Unauthorised access.
- Unsupported HTTP methods.

## 7. API Testing Checklist

- [ ] Correct HTTP method.
- [ ] Correct endpoint.
- [ ] Expected status code.
- [ ] Valid response structure.
- [ ] Correct data.
- [ ] Input validation.
- [ ] Authentication checks.
- [ ] Error handling.
- [ ] No sensitive data exposure.

## 8. Core Principle

An API should be tested for correctness, security and predictable behaviour—not merely whether it returns a response.