# Agent2Agent Protocol

**Agent2Agent (A2A)** is an open protocol for agents to discover and communicate with other agents across service boundaries. It is useful when specialists are independently deployed or built with different frameworks.

An A2A agent advertises metadata and skills in an agent card; callers use protocol messages to request work and receive responses, artifacts, or status updates.

> [!warning]
> An A2A `context_id` is not an authorization boundary. Authenticate callers at the transport or gateway layer.

## External references
- [Strands A2A documentation](https://strandsagents.com/docs/user-guide/sdk/multi-agent/agent-to-agent/)
- [A2A protocol](https://a2a-protocol.org/latest/)
