---
title: MCP Server Capabilities
aliases:
  - MCP Server Features
  - MCP Capabilities
tags:
  - AI/MCP
---

# MCP Server Capabilities

> [!abstract] What does an MCP server provide?
> An MCP server tells the AI application **what it can do** and **what information it can share**.

```mermaid
flowchart LR
    A[AI Application] <--> S[MCP Server]
    S --> T[Tools]
    S --> R[Resources]
    S --> P[Prompts]
```

## 1. Tools — do an action

Tools allow the AI application to perform an action.

| Tool example | Action |
| --- | --- |
| `search_web` | Search the web |
| `get_weather` | Get live weather |
| `query_database` | Query a database |
| `create_ticket` | Create a support ticket |

## 2. Resources — give information

Resources provide context that the AI can read.

| Resource example | Information |
| --- | --- |
| `project://readme` | Project overview |
| `file://notes/mcp.md` | A note or document |
| `db://schema` | Database structure |

## 3. Prompts — give a ready template

Prompts are reusable instructions from the server.

Example: **“Summarize this issue for a beginner.”**

## How the AI knows

When it connects, the server declares its capabilities. The AI application can then discover available tools, resources, and prompts before using them.

> [!important] Remember
> **Tools = do**  
> **Resources = read**  
> **Prompts = guide**

## Navigation

**Previous:** [[04 - MCP Practical Example]]
