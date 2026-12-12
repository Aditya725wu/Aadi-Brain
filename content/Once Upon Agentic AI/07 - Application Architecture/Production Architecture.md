# Production Architecture

## Separation of concerns
- **UI:** authentication-aware interaction and rendering.
- **API:** authorization, validation, request shaping, and streaming.
- **Agent service:** model/tool orchestration and bounded execution.
- **Data layer:** authoritative state, retrieval index, and audit records.
- **Observability:** structured logs, metrics, tracing, and alerts.

Use queues or async workflows for long-running jobs. Design idempotency for retries, apply timeouts to all dependencies, and include human approval for high-impact tools.

## External reference
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
