# 4.5 Request and Response Formats

## 1. Overview

This document defines the standard formats used for communication between the HackPlayBook frontend and backend.

All APIs should follow consistent request and response structures.

## 2. Request Format

API requests will primarily use JSON.

Example:

```json
{
  "projectId": "project_001",
  "message": "Analyse my project requirements."
}
```

### Request Rules

- Use meaningful field names.
- Use consistent data types.
- Include required fields.
- Reject invalid values.
- Avoid unnecessary information.
- Use camelCase for JSON field names.

## 3. Standard Response Format

Successful responses will follow this structure:

```json
{
  "success": true,
  "data": {
    "message": "Operation completed successfully"
  },
  "error": null
}
```

## 4. Response Fields

| Field | Type | Purpose |
|---|---|---|
| success | Boolean | Indicates operation success |
| data | Object or null | Contains returned information |
| error | Object or null | Contains error information |

For successful responses, `success` is true and `error` is null.

For unsuccessful responses, `success` is false and `error` contains the error details.

## 5. Data Consistency

All APIs should:

- Follow the same response structure.
- Use consistent field names.
- Return predictable data types.
- Avoid unnecessary nested structures.
- Include relevant identifiers.
- Use ISO 8601 timestamps with timezone information.

## 6. AI Response Format

AI-related endpoints should return structured information.

Example:

```json
{
  "success": true,
  "data": {
    "response": "Suggested development approach.",
    "recommendations": [
      "Define the backend components",
      "Establish API contracts"
    ],
    "limitations": []
  },
  "error": null
}
```

AI responses must be validated before being returned to the frontend.

# 4.6 Error Response Standards

## 7. Overview

Errors may occur because of invalid requests, unavailable services, provider failures or internal application problems.

HackPlayBook will use a consistent error-handling structure.

## 8. Standard Error Format

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The supplied project information is invalid."
  }
}
```

## 9. Error Fields

| Field | Type | Purpose |
|---|---|---|
| code | String | Identifies the error category |
| message | String | Explains the error |
| details | Object or null | Optional additional information |

The `details` field may be included when useful, especially for validation errors.

## 10. Error Categories

| Error Code | Meaning |
|---|---|
| VALIDATION_ERROR | Invalid request information |
| NOT_FOUND | Requested resource not found |
| RATE_LIMITED | Too many requests |
| AI_PROVIDER_ERROR | AI provider failure |
| EXTERNAL_SERVICE_ERROR | External service failure |
| SERVICE_TIMEOUT | Request timed out |
| INTERNAL_ERROR | Unexpected backend error |

## 11. HTTP Status Codes

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorised |
| 403 | Forbidden |
| 404 | Not Found |
| 422 | Validation Error |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 12. Error Handling Rules

- Never expose API keys or secrets.
- Never return internal stack traces to users.
- Provide understandable error messages.
- Log useful technical information safely.
- Handle external provider failures separately.
- Allow retries only when appropriate.
- Do not silently ignore failed operations.

## 13. Final Decision

HackPlayBook will use a consistent JSON response format and standardised error codes across its backend APIs.