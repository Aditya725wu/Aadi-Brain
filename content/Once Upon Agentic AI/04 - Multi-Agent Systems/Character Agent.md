# Character Agent

The Character Agent owns character-sheet questions: skills, inventory, attributes, and current status. It should return structured facts or a short recommendation, not alter persistent data unless a permitted tool confirms the change.

## Contract
- **Input:** player request plus authorized character context.
- **Output:** factual lookup, validated update proposal, or clarification.
- **Tools:** read-only character store by default.
- **Boundary:** no game-rule adjudication; delegate that to the Rules Agent.
