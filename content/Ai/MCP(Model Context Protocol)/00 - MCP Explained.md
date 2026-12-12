---
title: MCP Explained
aliases:
  - Model Context Protocol Explained
tags:
  - AI/MCP
  - AI/LLM
  - AI/Agents
---

# MCP Explained

> [!abstract] In one sentence
> **Model Context Protocol (MCP)** is an open protocol that lets an AI application discover and use external tools, resources, and prompts through a standard client–server interface.

## 1. The problem MCP solves

Without a standard, each AI application needs custom code for every external system it uses. With **N** AI applications/models and **M** tools, that can become **N × M** bespoke integrations.

For example, an e-commerce support bot may need to:

- query an order in MySQL,
- issue a refund through Razorpay, and
- notify the support team in Slack.

For each direct integration, developers usually have to call a vendor-specific API, parse its response, handle authentication, and maintain that code when the API changes. Switching a model or replacing MySQL with PostgreSQL may require more integration work.

MCP changes the shape of the problem: each **host** implements an MCP client, and each service exposes an MCP server. The model-facing application can then work with a common tool interface instead of vendor-specific endpoints.

> [!tip] Analogy
> MCP is like USB-C: a standard connection between the computer and compatible devices. It does not make the device more capable; it standardizes how it connects.

## 2. What MCP is—and is not

MCP is a communication protocol for AI applications. It is designed so that a host can discover capabilities at runtime and give their definitions to a model.

| Term | Meaning |
| --- | --- |
| **Model** | It is built for applications that use AI models. |
| **Context** | It can provide tool definitions, data/resources, prompts, and results to the model's application context. |
| **Protocol** | It defines interoperable messages and lifecycle rules, similar in spirit to HTTP. |

MCP does **not** grant permissions or abilities that the underlying service does not have. An MCP server can only perform operations allowed by its implementation, credentials, and the underlying API.

## 3. Tools: the unit of action

A **tool** is an executable capability exposed by an MCP server. It has a name, description, and input schema. A host can discover it, present it to the model, and invoke it with structured arguments.

```json
// Example tool arguments
{ "name": "mcp-demo" }
```

```json
// Example result
{ "id": 42, "status": "created" }
```

For example, an MCP server may expose `create_repository`, while internally it calls GitHub's `POST /user/repos` endpoint. If GitHub changes its REST details, the server can absorb that change; the host continues to use the tool contract.

Besides tools, MCP servers may expose **resources** (readable context) and **prompts** (reusable prompt templates). Support depends on the server and client capabilities.

## 4. Architecture: Host, Client, Server

| Component | Responsibility |
| --- | --- |
| **Host** | The AI application the user interacts with. It orchestrates model calls and MCP interactions. |
| **MCP client** | Lives in the host and connects to an MCP server. |
| **MCP server** | Exposes tools, resources, and/or prompts; it adapts an API, database, file system, or internal service. |
| **Underlying service** | The real database, SaaS API, internal service, or command that the server accesses. |

```mermaid
flowchart LR
    U[User] --> H[Host application]
    H --> L[LLM]
    H --> C[MCP client]
    C <--> DB[MCP server: orders]
    C <--> P[MCP server: payments]
    C <--> S[MCP server: Slack]
    DB --> MYSQL[(MySQL)]
    P --> R[Razorpay]
    S --> SL[Slack]
```

Credentials normally belong in the host/server integration layer—not in the model prompt. Still, an MCP server is security-sensitive software: apply least-privilege credentials, validate tool inputs, require confirmation for consequential actions, and review third-party servers before using them.

## 5. End-to-end example

Suppose a customer asks: **“Where is my order #4821?”**

1. **Discovery:** the client obtains available capabilities, including tool definitions and input schemas (for example, `tools/list`).
2. **Model turn:** the host sends the user's message and relevant tool definitions to the model.
3. **Decision:** the model chooses `query_orders` with `{ "order_id": 4821 }`. The model proposes the call; it does not contact MySQL directly.
4. **Execution:** the host invokes the tool through its MCP client. The order server queries MySQL and returns structured content.
5. **Response:** the host gives the tool result to the model, which can answer: “Your order has shipped and is expected Friday.”
6. **Follow-up:** if the user asks for a refund, the host can use the existing conversation context and invoke an appropriate payment tool—subject to the application's authorization and confirmation policy.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host + MCP client
    participant L as LLM
    participant M as Orders MCP server
    participant D as MySQL
    H->>M: tools/list
    M-->>H: tool definitions + schemas
    U->>H: Where is order #4821?
    H->>L: message + tools
    L-->>H: tool call: query_orders(4821)
    H->>M: tools/call
    M->>D: query order
    D-->>M: order record
    M-->>H: tool result
    H->>L: result
    L-->>H: customer-friendly answer
    H-->>U: Shipped, arriving Friday
```

## 6. Benefits and limits

| Area | Direct custom integrations | MCP approach |
| --- | --- | --- |
| Integration design | Every host adapts every tool API | Hosts and servers share one protocol contract |
| Discovery | Often hard-coded | Clients can discover advertised capabilities |
| Maintenance | API changes affect each integration | Server owners can isolate underlying API changes |
| Model switching | May require adapter work | Host-level MCP integration can remain the same |
| Secrets | Risk of being spread across application code | Keep them in controlled integration/server layers |

MCP does not remove the need for authentication, authorization, rate limits, validation, observability, or human approval. It also does not guarantee that every model, client, or server supports every protocol feature.

## 7. Stateless MCP and scaling

MCP protocol behavior depends on the version in use:

- **2025-11-25 and earlier** use an initialization handshake and can use connection/session-oriented behavior.
- **2026-07-28 (modern MCP)** is stateless at the protocol layer: each request stands alone, with no handshake or protocol session.

Stateless operation makes horizontal scaling simpler because a load balancer can route requests to any compatible server instance without session affinity. If your application needs cross-call state, represent it explicitly—for example, with a server-minted handle passed as a tool argument—and secure and expire that state appropriately.

> [!warning] Production note
> Confirm the protocol version supported by both your chosen MCP client and server. Many deployed implementations still use the earlier handshake-era protocol.

## 8. Who builds MCP servers?

| Type | Built by | Strengths | Considerations |
| --- | --- | --- | --- |
| Official/vendor | The service provider | Usually closest to the underlying API | Availability and feature scope vary |
| Open source | Community or maintainers | Useful starting point and broad coverage | Assess maintenance, security, and permissions |
| Custom | Your team | Fits internal systems and business rules | You operate and maintain it |
| Aggregator | Workflow/integration platform | Can expose many connected services | Review its permissions, reliability, and tool surface |

One server can expose one tool integration or many. Choose boundaries based on ownership, security isolation, operational needs, and how capabilities should be granted to users.

## 9. Quick reference

| Term | Meaning |
| --- | --- |
| **Tool** | An executable server capability with structured input and result content. |
| **`tools/list`** | Capability discovery for available tools and their schemas. |
| **`tools/call`** | Invocation of a named tool with arguments. |
| **Host** | The LLM-powered application that manages the user interaction. |
| **MCP client** | The host-side connection to an MCP server. |
| **MCP server** | The program that exposes MCP capabilities and integrates underlying systems. |
| **Resource** | Readable contextual data exposed by a server. |
| **Prompt** | A reusable prompt template exposed by a server. |
| **Aggregator** | A server that exposes tools across multiple services. |

## Further reading

- [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28)
- [MCP changelog](https://modelcontextprotocol.io/specification/draft/changelog)

## Navigation

**Next:** [[01 - Model Context Protocol]]
