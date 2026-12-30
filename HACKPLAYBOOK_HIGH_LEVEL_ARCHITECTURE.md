# HackPlayBook — High-Level System Architecture

## 1. Overview

HackPlayBook will follow a Modular Monolith architecture.

The application will contain one frontend application and one backend application, with separate internal modules responsible for different functionalities.

## 2. Architecture Diagram

```text
                    USER
                      |
                      v
             REACT FRONTEND
                      |
          +-----------+-----------+
          |                       |
          v                       v
    PROJECT MANAGER          AI ASSISTANT
          |                       |
          v                       v
       INDEXEDDB             FASTAPI BACKEND
                                  |
                       +----------+----------+
                       |                     |
                       v                     v
                  AI SERVICES         EXTERNAL SERVICES
                       |                     |
                       v                     v
                  LLM PROVIDER        DATASETS / TOOLS /
                                       EXTERNAL APIS
```

## 3. Component Responsibilities

| Component | Responsibility |
|---|---|
| React Frontend | User interface and navigation |
| Project Manager | Manage project information |
| IndexedDB | Store projects locally |
| FastAPI Backend | Handle backend operations |
| AI Services | Process AI-related requests |
| LLM Provider | Generate AI responses |
| External Services | Provide external datasets, tools and API information |

## 4. Architecture Decisions

1. Use a Modular Monolith architecture.
2. No mandatory user authentication.
3. Store project information locally using IndexedDB.
4. Keep AI API credentials on the backend.
5. Allow all eight intelligence modules to share relevant project context.
6. Support flexible navigation.
7. Keep external integrations separate from core application logic.
8. Design the system to support future collaboration features.

## 5. Data Flow

1. User interacts with the React frontend.
2. Project information is retrieved from local storage when needed.
3. User requests AI assistance.
4. Relevant project context is sent to the FastAPI backend.
5. Backend processes the request.
6. AI service communicates with the selected LLM provider.
7. The response is returned to the frontend.
8. Useful project outputs can be saved locally.

## 6. Architecture Approach

The initial MVP will use a single frontend and backend application with clearly separated internal modules.

Microservices and complex infrastructure will only be considered if future requirements justify them.