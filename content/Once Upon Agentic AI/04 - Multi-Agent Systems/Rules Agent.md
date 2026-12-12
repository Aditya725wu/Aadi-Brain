# Rules Agent

The Rules Agent interprets the game's rule corpus and explains which rule applies. It should cite a retrieved source passage where possible and distinguish an official rule from an optional house rule.

## Contract
- **Input:** action, relevant character facts, and edition/context.
- **Output:** rule interpretation, required roll/check, and confidence or source.
- **Boundary:** it advises; the Game Master decides narrative consequences.
