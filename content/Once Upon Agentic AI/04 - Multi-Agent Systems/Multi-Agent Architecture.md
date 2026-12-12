# Multi-Agent Architecture

Use multiple agents when work naturally splits into specialist domains, permissions, or deployment boundaries—not merely because a task is complex.

```mermaid
flowchart LR
 U[Player] --> O[Orchestrator / Game Master]
 O --> C[Character agent]
 O --> R[Rules agent]
 O --> T[Approved tools]
 C --> O
 R --> O
```

Keep one coordinator responsible for final user-facing answers, define explicit handoff contracts, and pass only the context each specialist needs.

## External reference
- [Strands multi-agent patterns](https://strandsagents.com/docs/user-guide/sdk/multi-agent/multi-agent-patterns/)
