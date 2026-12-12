# Model Context Protocol

MCP is an open protocol for connecting AI applications to external tools, resources, and prompts. A host contains an MCP client; an MCP server exposes capabilities. The model proposes a tool call while the host executes it through the client.

```mermaid
flowchart LR
  A[Agent host] --> C[MCP client] --> S[MCP server] --> X[External service]
```

MCP standardizes integration; it does not remove authentication, authorization, validation, or approval requirements.

## References
- [[Ai/MCP(Model Context Protocol)/00 - MCP Explained|MCP Explained]]
- [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28)
