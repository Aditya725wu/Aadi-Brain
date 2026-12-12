# Custom Dice Tool

A dice tool is a safe interface around controlled randomness. Validate the requested range and return only the result.

```python
import random
from strands import tool

@tool
def roll_dice(sides: int = 20) -> int:
    """Roll one die; sides must be 2–100."""
    if not 2 <= sides <= 100:
        raise ValueError("sides must be between 2 and 100")
    return random.randint(1, sides)
```

Record the result when auditability matters; keep dice execution separate from narrative generation.

## External reference
- [Strands custom tools](https://strandsagents.com/docs/user-guide/concepts/tools/custom-tools/)
