# Mahitva — Memory Layer for AI Agents

Mahitva is a **local-first persistent memory layer** for AI agents.  
It solves a core problem: **AI agents lose context between runs**.

Mahitva provides:
- Persistent memory storage
- Context retrieval by agent_id
- Local JSON-based memory store
- Simple HTTP API
- Multi-language SDK (starting with Python)

---

## Problem

AI agents today:
- Forget decisions after process restarts
- Lose debugging context across days
- Require developers to re-read logs
- Have no standard memory layer

Mahitva fixes this by giving agents a **long-term memory vault**.

---

## Example

An AI agent makes a decision today.  
Tomorrow it continues work — with full memory restored.

---

## 5-line Usage Example

```python
from sdk.memory import MemoryClient

mem = MemoryClient(agent_id="agent_1")
mem.store("User prefers dark mode")
print(mem.retrieve("preferences")) 