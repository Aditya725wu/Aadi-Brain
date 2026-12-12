---
title: Agentic AI vs Generative AI
tags:
  - AWS
  - Artificial-Intelligence
  - Agentic-AI
  - Fundamentals
  - Strands-Agents
status: completed
workshop: Once Upon Agentic AI
---

# Agentic AI vs Generative AI

## 1. Generative AI

Generative AI is a type of artificial intelligence that generates new content based on user input and learned patterns.

It can generate text, code, images, audio and other forms of content.

In a basic generative AI application, the user provides a prompt, the model processes the information, and a response is generated.

### Architecture

```mermaid
flowchart LR
    A[User Input] --> B[Language Model]
    B --> C[Generated Response]
```

### Characteristics

- Primarily focuses on content generation.
- Processes user instructions through prompts.
- Generates responses using learned patterns and provided context.
- Does not inherently execute external operations.
- Relies on the surrounding application for additional capabilities.

### Example

**User:** Write a Python function to calculate the square root of a number.

**Generative AI:** Generates the required Python code.

The code is generated, but it is not necessarily executed.

---

## 2. Agentic AI

Agentic AI refers to systems in which an AI model operates within a goal-directed architecture that allows it to make decisions, select tools, execute operations and observe results.

Instead of simply generating a response, an agentic system can interact with its environment to accomplish a task.

### Architecture

```mermaid
flowchart TD
    A[User Input] --> B[AI Agent]
    B --> C[Language Model]
    C --> D{Tool Required?}
    D -->|Yes| E[Execute Tool]
    E --> F[Observe Result]
    F --> C
    D -->|No| G[Final Response]
```

### Characteristics

- Goal-oriented task execution.
- Dynamic decision-making.
- External tool integration.
- Context retrieval and memory support.
- Multi-step task execution.
- Ability to observe results and adjust subsequent actions.
- Operates within defined permissions and execution limits.

---

## 3. Core Components of Agentic AI

| Component | Responsibility |
|---|---|
| Language Model | Understands input and determines possible actions |
| Agent | Coordinates the execution workflow |
| Tools | Perform external operations |
| Memory | Preserves relevant context |
| Knowledge Base | Provides external information |
| Environment | Contains resources the agent can interact with |
| Guardrails | Define permissions, restrictions and execution boundaries |

### Component Architecture

```mermaid
flowchart TD
    U[User] <--> A[AI Agent]
    A <--> L[Language Model]
    A <--> T[External Tools]
    A <--> M[Memory]
    A <--> K[Knowledge Base]
    T <--> E[External Environment]
```

> [!NOTE]
> Not every agent requires memory, a knowledge base or multiple tools. These components depend on the application's requirements.

---

## 4. Generative AI vs Agentic AI

| Parameter | Generative AI | Agentic AI |
|---|---|---|
| Primary objective | Content generation | Goal-directed task execution |
| Workflow | Prompt and response | Model, action and observation loop |
| Tool integration | Not inherent | Supported through agent architecture |
| Decision-making | Generates possible answers | Can select appropriate actions |
| Execution | Produces content | Can execute authorized operations |
| Memory | Caller-supplied context | Can integrate memory systems |
| Interaction | Usually individual responses | Can perform multi-step tasks |
| Architecture | Model-centric | System-centric |
| Example | Text generation | AI coding agent |

---

## 5. Practical Example From Our Workshop

During the AWS **Once Upon Agentic AI** workshop, we explored this difference through an AI-powered role-playing game.

### Generative AI Approach

The player asks the Game Master to roll a dice.

The language model generates a response:

"I rolled a 17."

However, this number may simply be generated text rather than the result of an actual dice-rolling operation.

### Agentic AI Approach

The Game Master understands that a dice roll is required, invokes the appropriate tool and uses the returned result to continue the game.

```mermaid
sequenceDiagram
    participant P as Player
    participant A as Game Master Agent
    participant L as Language Model
    participant T as Dice Tool

    P->>A: Roll a d20
    A->>L: Process instruction
    L-->>A: Request dice tool
    A->>T: Execute dice roll
    T-->>A: Dice result
    A->>L: Provide tool result
    L-->>A: Generate narrative
    A-->>P: Return game outcome
```

### Technologies Used

| Technology | Purpose |
|---|---|
| Amazon Bedrock | Foundation model access |
| Amazon Nova Lite | Language understanding |
| Strands Agents SDK | Agent orchestration |
| Python | Custom tool implementation |
| MCP | External tool communication |
| A2A | Communication between agents |

> [!IMPORTANT]
> The language model decides when a dice roll is required, while the external tool performs the actual operation.

---

## 6. Real-World Applications

- AI coding assistants
- Cloud infrastructure automation
- Intelligent customer support
- Automated research assistants
- Multi-agent systems
- AI-powered game development
- DevOps automation
- Enterprise workflow automation

---

## 7. Limitations and Safety

Agentic AI does not automatically guarantee reliability, accuracy or complete autonomy.

The surrounding application must define:

- Tool permissions
- Authentication and authorization
- Execution limits
- Human approval requirements
- Error handling
- Cost controls
- Termination conditions

An agent should only execute operations within its authorized boundaries.

---

## 8. Key Takeaways

> [!TIP] Remember
> Generative AI produces content.
>
> Agentic AI combines model capabilities with tools and an execution workflow to accomplish tasks.

- A language model is a component of an agentic system.
- Tools enable actual software operations.
- Agents coordinate model decisions and tool execution.
- Memory and knowledge retrieval can improve contextual understanding.
- Agentic AI builds upon generative AI rather than replacing it.

---

## Related Notes

- [[Agentic Execution Loop]]
- [[Amazon Bedrock and Nova Lite]]
- [[Strands Agents SDK]]
- [[Game Master Agent]]
- [[Built-in Tools]]
- [[Custom Dice Tool]]
- [[Model Context Protocol]]
- [[Agent2Agent Protocol]]
- [[Multi-Agent Architecture]]

## External References

- [Strands Agents - Agent Concepts](https://strandsagents.com/docs/user-guide/concepts/agents/)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
