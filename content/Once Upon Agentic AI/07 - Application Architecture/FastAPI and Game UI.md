# FastAPI and Game UI

FastAPI can expose the Game Master as an HTTP API. The UI sends player actions; the backend owns credentials, agent execution, validation, and persistence.

```mermaid
flowchart LR
 UI[Game UI] --> API[FastAPI]
 API --> AG[Strands Game Master]
 AG --> T[Tools / MCP]
 AG --> DB[(State store)]
```

Never expose AWS credentials or unrestricted MCP endpoints to the browser. Authenticate users, rate-limit requests, validate API payloads, and return safe error messages.

## External reference
- [FastAPI documentation](https://fastapi.tiangolo.com/)
