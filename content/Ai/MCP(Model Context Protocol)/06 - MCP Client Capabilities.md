---
title: MCP Client Capabilities
aliases:
  - MCP Client Features
tags:
  - AI/MCP
---

# MCP Client Capabilities

> [!abstract] What does an MCP client do?
> The **MCP client** is inside the AI application. It connects to an MCP server and uses the server's capabilities.

```mermaid
flowchart LR
    A[AI Application / LLM] --> C[MCP Client]
    C <--> S[MCP Server]
    S --> T[Tools, Resources, Prompts]
```

## Main Client Capabilities

| Client capability  | Meaning                                          |
| ------------------ | ------------------------------------------------ |
| **Connect**        | Connect to an MCP server.                        |
| **Discover**       | Find the server's tools, resources, and prompts. |
| **Call tools**     | Ask the server to perform an action.             |
| **Read resources** | Get information from a resource.                 |
| **Get prompts**    | Request a reusable prompt template.              |
| **Handle results** | Give the returned result to the AI application.  |

## Example

For the question **“Find my open GitHub issues”**:

1. The client discovers a GitHub server and its tools.
2. It calls the `list_issues` tool.
3. The server returns the issues.
4. The client passes them to the LLM for a final answer.

> [!important] Remember
> **Client = asks and receives**  
> **Server = provides and performs**

## Navigation

**Previous:** [[05 - Understanding MCP in Simple Words]]
