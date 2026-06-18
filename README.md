# agent-knowledge-lab

Runtime-neutral sandbox for canonical agent knowledge and contracts.

This space is intentionally outside HireSeek and outside Claude Code skills.
HireSeek is currently the first consumer through `AGENT_KNOWLEDGE_HOME`.

Current first cut:

- `contracts/boss-greeting.v1.yaml`: BOSS greeting capability contract
- `schemas/contacted-candidate.v1.schema.json`: structured contacted candidate schema
- `adapters/hireseek/README.md`: how HireSeek consumes this sandbox

Private facts, secrets, company/job data, and account state do not live here.
They stay in each consumer runtime's private configuration.
