# Decision log

## Existing choices observed at 4461cf8

- Edition 1 reconciles directed pairs and preserves provenance. Separate review keeps interpretive judgments out of verified results. [Methodology](../METHODOLOGY.md)
- The site uses static JSON and browser scripts while SQLite ships separately. Loading a single book limits transfer and inbound coverage. [Architecture](ARCHITECTURE.md)

## 2026-12-15 · Owner-directed synchronization

GitHub main governs shared state. ChatGPT proposes scoped plans and Codex verifies implementation against the repository. The owner retains major architecture and publication decisions. Use a compact dated snapshot and explicit transfers so stale project copies can be detected. No runtime integration added.

For future entries record date, approval status, decision, rationale, consequences and supporting revision.
