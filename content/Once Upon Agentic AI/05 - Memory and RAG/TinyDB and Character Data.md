# TinyDB and Character Data

TinyDB is a lightweight document-oriented local database suitable for a workshop prototype. Store character records under stable IDs and validate fields before writing.

```python
from tinydb import TinyDB, Query
db = TinyDB("characters.json")
db.upsert({"id": "aria", "hp": 12, "inventory": ["rope"]}, Query().id == "aria")
```

For production, assess concurrency, backups, access control, and migration needs; a local JSON-backed database is usually not the final persistence layer.

## External reference
- [TinyDB documentation](https://tinydb.readthedocs.io/)
