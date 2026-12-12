# FastMCP Dice Server

FastMCP is a framework for writing MCP servers. A dice server exposes the dice function over MCP so compatible clients can discover and call it.

```python
from fastmcp import FastMCP
import random
mcp = FastMCP("Dice Server")

@mcp.tool()
def roll_d20() -> int:
    """Roll a twenty-sided die."""
    return random.randint(1, 20)
```

Keep credentials and authorization logic on the server side. Use stdio for a local exercise; assess remote transport and authentication before deployment.

## External references
- [FastMCP documentation](https://gofastmcp.com/)
- [Strands MCP tools](https://strandsagents.com/docs/user-guide/concepts/tools/mcp-tools/)
