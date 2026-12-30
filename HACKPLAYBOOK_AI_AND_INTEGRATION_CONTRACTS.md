# 4.7 AI Request and Response Contracts

## 1. Overview

This section defines how the frontend communicates with the AI infrastructure through the FastAPI backend.

All AI modules will use shared infrastructure with specialised workflows.

## 2. AI Request Structure

Example:

```json
{
  "projectId": "project_001",
  "moduleId": "problem_intelligence",
  "message": "Analyse this problem statement.",
  "context": {
    "problemStatement": "Develop a climate forecasting solution."
  }
}
```

## 3. Required Request Fields

| Field | Type | Description |
|---|---|---|
| projectId | String | Associated project |
| moduleId | String | Requesting module |
| message | String | User instruction |

The context field is optional and should contain only relevant project information.

## 4. AI Response Structure

Example:

```json
{
  "success": true,
  "data": {
    "response": "The project focuses on climate forecasting.",
    "recommendations": [
      "Evaluate available climate datasets",
      "Identify suitable forecasting models"
    ],
    "limitations": [
      "Dataset quality has not yet been verified"
    ]
  },
  "error": null
}
```

## 5. AI Contract Rules

- Validate all incoming requests.
- Validate the requesting module.
- Include only relevant project context.
- Keep provider credentials on the backend.
- Validate AI responses.
- Identify unsupported or uncertain information.
- Handle provider failures.
- Never automatically execute generated code.

## 6. AI Data Sharing

Before sending project information to an external AI provider, the platform must clearly explain the relevant data-sharing behaviour.

Only necessary information should be transmitted.

# 4.8 External Integration Contracts

## 7. Overview

External integrations allow HackPlayBook to retrieve information from selected dataset platforms, developer-tool sources and AI providers.

Each integration must follow a consistent internal contract.

## 8. Integration Request Structure

Example:

```json
{
  "provider": "dataset_provider",
  "query": "Climate forecasting datasets",
  "filters": {
    "format": "CSV"
  }
}
```

The provider name is an internal identifier for a configured integration, not an arbitrary URL supplied by the user.

## 9. Integration Response Structure

Example:

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "name": "Example Climate Dataset",
        "description": "Climate observations for analysis.",
        "source": "Example Dataset Provider",
        "reference": "https://example.com/dataset",
        "licence": "Not verified",
        "retrievedAt": "2026-12-30T10:00:00Z"
      }
    ]
  },
  "error": null
}
```

The example is illustrative, not a real dataset listing.

## 10. Integration Requirements

Each integration should:

- Use an approved provider adapter.
- Validate requests and responses.
- Apply reasonable timeouts.
- Respect provider rate limits.
- Follow licensing and usage restrictions.
- Track source information.
- Handle unavailable providers.

## 11. Source Information

Where available, external results should include:

- Provider name.
- Original resource reference.
- Retrieval timestamp.
- Last updated timestamp.
- Licence information.
- Verification status.

Missing information must be labelled as unavailable or unverified rather than invented.

## 12. Integration Failure Handling

If an external provider fails:

1. Identify the failure.
2. Return a standard error response.
3. Avoid exposing internal credentials.
4. Offer a retry when appropriate.
5. Use an alternative source only when configured and suitable.

## 13. Final Decision

AI requests and external integrations will use structured contracts.

The backend will validate incoming requests, normalise provider responses and return consistent data to the frontend.