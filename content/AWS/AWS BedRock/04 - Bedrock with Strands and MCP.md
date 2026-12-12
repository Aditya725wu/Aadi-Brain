---
title: Amazon Bedrock with Strands and MCP
aliases:
  - Bedrock Strands MCP
tags:
  - AWS/Bedrock
  - AI/Agents
  - AI/MCP
---

# Amazon Bedrock with Strands and MCP

> [!abstract] In one line
> **Strands Agents** can use Amazon Bedrock as the model provider and connect the agent to external capabilities through MCP servers.

## The roles

| Component | Role |
| --- | --- |
| **Amazon Bedrock** | Provides access to the selected foundation model through AWS runtime APIs. |
| **Strands Agent** | Runs the agent loop: gives the model instructions/tools, receives tool requests, executes permitted tools, and continues the conversation. |
| **MCP client** | The Strands-side connector to an MCP server. |
| **MCP server** | Exposes external tools—such as a database, documentation service, or internal API—using the Model Context Protocol. |

```mermaid
flowchart LR
    U[User] --> A[Strands Agent]
    A -->|inference| B[Amazon Bedrock]
    B -->|tool request| A
    A -->|MCP client| M[MCP server]
    M --> X[External service / data]
    X --> M --> A --> U
```

The model decides *which* tool it would like to use from the available definitions. The agent application executes the tool call and returns its result to the model. This separation is important: the model should not receive broad credentials or bypass authorization rules.

## Basic Python setup

```python
from strands import Agent
from strands.models import BedrockModel

model = BedrockModel(
    model_id="<validated-model-or-inference-profile-id>",
    temperature=0.2,
)
agent = Agent(model=model)

response = agent("Summarize the latest support tickets.")
print(response)
```

Strands uses Bedrock as its default model provider when an agent is created without an explicit model configuration. Specify a model ID when you require predictable model selection.

## Connecting an MCP server

The following example starts a local MCP server through the `stdio` transport and supplies its discovered tools to a Strands agent.

```python
from mcp import StdioServerParameters, stdio_client
from strands import Agent
from strands.tools.mcp import MCPClient

mcp_client = MCPClient(lambda: stdio_client(
    StdioServerParameters(
        command="uvx",
        args=["awslabs.aws-documentation-mcp-server@latest"],
    )
))

with mcp_client:
    tools = mcp_client.list_tools_sync()
    agent = Agent(tools=tools)
    print(agent("Find the Bedrock documentation for Converse."))
```

> [!warning] Security and operations
> Treat MCP tools as privileged integrations. Use least-privilege IAM roles and service credentials, allow-list trusted servers/tools, validate inputs and outputs, log tool activity without exposing secrets, and require human confirmation for high-impact actions such as refunds, deletes, or deployments.

## Practical flow

1. Configure AWS credentials and Bedrock permissions, including `bedrock:InvokeModel` and streaming permission if required.
2. Select a Bedrock model that supports the agent features you need (for example, tool use and streaming).
3. Connect Strands to an MCP server via a supported transport.
4. Discover tools and make only the approved subset available to the agent.
5. Let the agent run the model/tool loop; enforce application-level authorization before consequential tool calls.
6. Evaluate tool correctness, latency, errors, and security boundaries in realistic tests.

## External references

- [Strands: Amazon Bedrock model provider](https://strandsagents.com/docs/user-guide/sdk/model-providers/amazon-bedrock/)
- [Strands: Connect an agent to MCP tools](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/tools/mcp-tools/)
- [Amazon Bedrock inference permissions](https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html)
- [[Ai/MCP(Model Context Protocol)/00 - MCP Explained|MCP Explained]]

## Navigation

**Previous:** [[03 - Model Inference]]
