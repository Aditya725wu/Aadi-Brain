# Agentic Execution Loop

```mermaid
flowchart LR
    G[User goal] --> M[Model decides]
    M -->|answer| R[Return response]
    M -->|tool request| T[Host validates and executes tool]
    T --> O[Observation / tool result]
    O --> M
```

1. The host gives the model a goal, context, and permitted tools.
2. The model responds or requests a tool.
3. The host authorizes and executes the tool.
4. The result becomes context for the next model turn.
5. End on a final answer, budget/timeout, error, or approval boundary.

Design explicit limits for turns, tokens, retries, tool permissions, and side effects.

## External reference
- [Strands agent loop](https://strandsagents.com/docs/user-guide/concepts/agents/agent-loop/)
