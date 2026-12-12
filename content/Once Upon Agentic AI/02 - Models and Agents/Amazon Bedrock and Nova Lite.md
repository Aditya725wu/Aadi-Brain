---
title: Amazon Bedrock and Nova Lite
tags:
  - AWS
  - Amazon-Bedrock
  - Foundation-Models
  - Amazon-Nova
  - Agentic-AI
status: completed
workshop: Once Upon Agentic AI
---

# Amazon Bedrock and Nova Lite

## 1. What is Amazon Bedrock?

Amazon Bedrock is a fully managed AWS service that provides access to foundation models through APIs.

It allows developers to build generative AI and agentic AI applications without managing the underlying model infrastructure.

Instead of downloading, hosting and maintaining large language models ourselves, we can access supported models through Amazon Bedrock.

### Key Features

- Access to foundation models from different providers.
- Managed model infrastructure.
- API-based model access.
- Integration with AWS security and IAM.
- Support for knowledge retrieval and AI applications.
- Support for model inference and tool calling, depending on the selected model.
- Integration with other AWS services.

> [!IMPORTANT]
> Amazon Bedrock is an AWS service, not an AI model.

---

## 2. Understanding Amazon Bedrock Architecture

```mermaid
flowchart TD
    A[Developer Application] --> B[Amazon Bedrock API]
    B --> C[Amazon Nova]
    B --> D[Anthropic Claude]
    B --> E[Meta Llama]
    B --> F[Other Supported Models]
```

Amazon Bedrock provides a managed interface through which applications can access different foundation models.

The developer selects a model according to the application's requirements.

---

## 3. What is Amazon Nova?

Amazon Nova is a family of foundation models developed by Amazon.

Different Nova models are designed for different requirements, such as text generation, multimodal understanding, reasoning, image generation and video generation.

### Original Nova Understanding Models

| Model | Purpose |
|---|---|
| Nova Micro | Efficient text-only processing |
| Nova Lite | Cost-efficient multimodal processing |
| Nova Pro | More demanding multimodal tasks |
| Nova Premier | Complex reasoning and advanced tasks |

> [!NOTE]
> This table describes the original Nova understanding model family, not the complete current Nova model catalog.

---

## 4. What is Amazon Nova Lite?

Amazon Nova Lite is a foundation model designed to balance intelligence, response latency and cost efficiency.

It supports multimodal inputs such as text, images and video, with text output.

### Key Capabilities

- Natural language understanding.
- Text generation.
- Reasoning and instruction following.
- Multimodal input processing.
- Tool selection through supported tool-calling interfaces.
- Conversational applications.
- Agentic AI applications.

### Why Did We Use Nova Lite?

In our Once Upon Agentic AI workshop, Nova Lite was used to power the intelligence of the Game Master.

Its responsibilities included:

- Understanding player instructions.
- Generating game narratives.
- Determining when tools were required.
- Interpreting dice-rolling results.
- Generating contextual game responses.

---

## 5. Bedrock vs Nova Lite vs Strands Agents

| Component | Responsibility |
|---|---|
| Amazon Bedrock | Provides managed model access |
| Amazon Nova Lite | Understands instructions and generates model responses |
| Strands Agents SDK | Manages agent execution and tool orchestration |
| Python Tools | Perform actual software operations |
| Developer | Defines tools, permissions and application behaviour |

### System Architecture

```mermaid
flowchart LR
    U[Player] <--> A[Strands Agent]
    A <-->|API Requests| B[Amazon Bedrock]
    B <--> N[Amazon Nova Lite]
    A <--> T[Python Tools]
```

> [!TIP] Easy way to remember
> - Bedrock = Model access platform
> - Nova Lite = Intelligence
> - Strands = Agent orchestration
> - Tools = Execution capabilities

---

## 6. What is Model Inference?

Model inference is the process of providing input to a trained AI model and obtaining a prediction or generated response.

When our agent sends an instruction to Amazon Bedrock, the selected model processes that instruction and returns a result.

```mermaid
flowchart LR
    A[Input Prompt] --> B[Model Inference]
    B --> C[Generated Output]
```

### Example

Input:

"Describe a mysterious castle."

Output:

"The ancient castle stands beyond a dark forest, surrounded by mist."

The model generates a response without being retrained for every request.

---

## 7. What is a Model ID?

A model ID is an identifier used to specify which foundation model an application wants to access.

### Nova Lite Model ID

```text
amazon.nova-lite-v1:0
```

A model ID tells Amazon Bedrock which model should process the request.

Some deployment configurations require an inference profile rather than a direct model ID.

### Example Inference Profile ID

```text
us.amazon.nova-lite-v1:0
```

Inference profiles can enable inference across supported AWS Regions.

> [!WARNING]
> Model availability, inference profiles and supported Regions may change. Verify them before deployment.

---

## 8. Practical Implementation Using Strands Agents

### Install Dependencies

```bash
pip install strands-agents boto3
```

### Python Implementation

```python
from strands import Agent
from strands.models import BedrockModel

model = BedrockModel(
    model_id="amazon.nova-lite-v1:0",
    region_name="us-east-1",
    temperature=0.7
)

agent = Agent(
    model=model,
    system_prompt="You are an intelligent Game Master."
)

agent("Describe a mysterious forest.")
```

### Code Explanation

| Code | Responsibility |
|---|---|
| Agent | Creates the AI agent |
| BedrockModel | Configures the Bedrock model provider |
| model_id | Selects the foundation model |
| region_name | Specifies the AWS Region |
| temperature | Influences output variation |
| system_prompt | Defines the agent's role and behaviour |
| agent() | Invokes the agent |

This example requires valid AWS credentials, model access and appropriate IAM permissions.

Depending on the Region and account configuration, an inference profile ID may be required instead.

---

## 9. How the Request Flows

```mermaid
sequenceDiagram
    participant U as Player
    participant S as Strands Agent
    participant B as Amazon Bedrock
    participant N as Nova Lite

    U->>S: Describe a mysterious forest
    S->>B: Send model request
    B->>N: Perform inference
    N-->>B: Model output
    B-->>S: API response
    S-->>U: Final narrative
```

### Working

1. The player provides an instruction.
2. Strands prepares the model request.
3. The request is sent to Amazon Bedrock.
4. Bedrock invokes the selected model.
5. Nova Lite generates the model output.
6. Strands processes the response.
7. The final response is returned to the player.

When the model requests a tool, Strands can execute the tool and send its result back to the model before producing the final answer.

---

## 10. Amazon Bedrock Converse API

The Converse API provides a consistent conversational interface across supported Bedrock models.

It allows applications to send messages, system instructions and supported inference configurations.

Depending on the model, it also supports tool calling and multimodal content.

### Direct Implementation Using Boto3

```python
import boto3

client = boto3.client(
    "bedrock-runtime",
    region_name="us-east-1"
)

response = client.converse(
    modelId="amazon.nova-lite-v1:0",
    messages=[
        {
            "role": "user",
            "content": [
                {"text": "Explain Agentic AI."}
            ]
        }
    ]
)

print(
    response["output"]["message"]["content"][0]["text"]
)
```

### Strands vs Direct Bedrock API

| Direct Bedrock API | Strands Agents SDK |
|---|---|
| Direct model communication | Agent framework |
| Manual conversation management | Managed agent conversation |
| Manual tool execution loop | Built-in tool orchestration |
| Lower-level interface | Higher-level abstraction |

---

## 11. Amazon Bedrock vs AgentCore Runtime

These two services have different responsibilities.

| Amazon Bedrock | AgentCore Runtime |
|---|---|
| Provides foundation model access | Hosts agent applications |
| Performs model inference | Runs agent application code |
| Processes model requests | Manages agent execution infrastructure |

```mermaid
flowchart TD
    U[User] --> R[AgentCore Runtime]
    R --> A[Strands Agent]
    A <--> B[Amazon Bedrock]
    B <--> N[Amazon Nova Lite]
    A <--> T[External Tools]
```

> [!IMPORTANT]
> Bedrock provides model access. AgentCore Runtime provides an execution environment for the agent application.

---

## 12. Security and Cost Considerations

- Configure AWS credentials securely.
- Use IAM roles and least-privilege permissions.
- Never hardcode AWS access keys.
- Verify model availability in the selected Region.
- Monitor model invocation costs.
- Understand token usage.
- Select models based on actual application requirements.

Model selection should consider accuracy, latency, cost, tool-calling reliability and supported input types.

---

## 13. Key Takeaways

- Amazon Bedrock is a managed foundation model service.
- Amazon Nova is a family of foundation models.
- Nova Lite is one model within that family.
- Strands Agents SDK connects model capabilities with agent workflows.
- Model IDs identify the model or inference configuration.
- The Converse API provides a standardized conversational interface.
- Bedrock performs model inference, while AgentCore Runtime hosts agent applications.

> [!SUCCESS] Workshop Learning
> We used Amazon Bedrock to access Nova Lite, Nova Lite to provide intelligence, and Strands Agents SDK to build an AI-powered Game Master.

---

## Related Notes

- [[Agentic AI vs Generative AI]]
- [[Agentic Execution Loop]]
- [[Strands Agents SDK]]
- [[Game Master Agent]]
- [[Built-in Tools]]
- [[AgentCore Runtime]]
- [[IAM and SigV4]]

## External References

- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Amazon Nova Lite Model Card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html)
- [Strands Agents - Amazon Bedrock](https://strandsagents.com/docs/user-guide/sdk/model-providers/amazon-bedrock/)
- [Amazon Nova Converse API](https://docs.aws.amazon.com/nova/latest/userguide/code-examples-converse.html)
