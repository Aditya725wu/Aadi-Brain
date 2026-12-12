# Memory vs Application State

| Memory | Application state |
|---|---|
| Context that may help future reasoning | Authoritative data needed for correctness |
| Can be summarized, retrieved, or expired | Must be transactional, validated, and auditable |
| Example: a player's narrative preference | Example: hit points, inventory, account permissions |

Never rely on model memory as the source of truth for inventory, money, authorization, or irreversible actions.
