---
"mattpocock-skills": patch
---

`improve-codebase-architecture` now reads `docs/agents/architecture.md` before anything else and scans in two passes: architecture conformance first (practices to keep and avoid, exemplar shape, design patterns), then general deepening only within the doc. The report groups conformance candidates first, each card quotes the rule it enforces, and the top recommendation prefers a conformance gap.
