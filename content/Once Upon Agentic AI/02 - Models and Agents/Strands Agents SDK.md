# Strands Agents SDK

Strands is an agent SDK that manages the model/tool loop. An `Agent` combines a model provider, system prompt, tools, session or memory configuration, and hooks.

```python
from strands import Agent
agent = Agent(system_prompt="You are a concise game master.")
result = agent("Start a fantasy adventure.")
```

Start with a focused system prompt and a small tool surface. Add observability before adding autonomy.

## External reference
- [Strands quickstart](https://strandsagents.com/docs/user-guide/quickstart/)
