# API Design and Communication

## 1. What is an API?

API stands for Application Programming Interface.

An API defines how two software components communicate with each other.

Think of a restaurant:

- Customer: Frontend.
- Waiter: API.
- Kitchen: Backend.
- Food: Response.

The customer makes a request through the waiter.

The waiter communicates with the kitchen and returns the result.

Similarly, an API allows one software component to request functionality or information from another.

## 2. What is an API Endpoint?

An endpoint is a specific address through which an API provides functionality.

Example:

```text
GET /api/users
POST /api/users
GET /api/users/10
DELETE /api/users/10
```

Each endpoint serves a particular purpose.

## 3. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Submit information or create a resource |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

## 4. REST API

REST is an architectural style commonly used to design web APIs.

REST APIs commonly use HTTP and structured resource URLs.

Example:

```text
GET    /api/products
GET    /api/products/5
POST   /api/products
PATCH  /api/products/5
DELETE /api/products/5
```

## 5. JSON Communication

JSON is a commonly used format for exchanging structured data.

Example:

```json
{
  "name": "Ravi",
  "department": "AI and DS",
  "year": 2
}
```

The frontend and backend can exchange information in this format.

## 6. API Request and Response

Example:

Request:

```http
POST /api/predict
Content-Type: application/json
```

```json
{
  "attendance": 85,
  "internal_marks": 78
}
```

Response:

```json
{
  "prediction": "Good Performance"
}
```

The actual response should include suitable status codes and error handling.

## 7. Other API Communication Styles

### GraphQL

Allows clients to request specific data through a GraphQL query.

Useful when clients need flexible data selection.

### WebSocket

Provides a persistent, two-way communication channel.

Useful for:
- Chat applications.
- Live notifications.
- Real-time collaboration.

### gRPC

Uses Protocol Buffers and RPC-based communication.

Useful for certain service-to-service communication scenarios where efficient structured communication is important.

### Webhooks

Allow one service to notify another service when an event occurs.

Example:

A payment provider notifies an application after a payment event.

## 8. API Documentation

API documentation explains:

- Available endpoints.
- HTTP methods.
- Required parameters.
- Request formats.
- Response formats.
- Authentication.
- Error responses.

Useful tools:
- OpenAPI.
- Swagger UI.
- Postman.
- Bruno.

FastAPI can generate OpenAPI documentation automatically.

## 9. API Security

Important practices:

- Use HTTPS.
- Validate incoming data.
- Authenticate protected requests.
- Apply authorization checks.
- Protect API credentials.
- Implement rate limits where appropriate.
- Avoid exposing sensitive information.

## 10. API Integration Workflow

1. Identify the API.
2. Read its official documentation.
3. Understand authentication.
4. Identify endpoints.
5. Understand request and response formats.
6. Test using sample requests.
7. Integrate into the backend.
8. Implement error handling.
9. Validate the integration.

## 11. API Integration Checklist

- [ ] Official documentation reviewed.
- [ ] API credentials configured securely.
- [ ] Endpoints understood.
- [ ] Request format understood.
- [ ] Response format understood.
- [ ] Rate limits checked.
- [ ] Error handling implemented.
- [ ] Integration tested.

## Expected Output

A documented API communication plan between the application's components and external services.