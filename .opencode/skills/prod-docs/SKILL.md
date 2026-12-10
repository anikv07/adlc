---
name: prod-docs
description: Produce production-grade user, operator, and API documentation for the shipped slice set. Use during phase:docs.
---

# Production documentation

**Inputs:** `01-research.md`, `02-hld.md`, `contracts/`, merged commits, `ac-traceability.md`, template `.opencode/templates/04-docs-demo.md`.

**Steps**
1. Enumerate user-facing changes from the ACs. Each user-facing AC needs a doc entry.
2. Write or update:
   - **User guide:** the task the user performs, step by step, with the observable result.
   - **API or contract reference:** generated from `contracts/` where possible. Document idempotency keys and error codes.
   - **Operator notes:** config, migration steps, rollback, and monitoring signals.
   - **Changelog entry.**
3. Every example must be runnable. Run it against the running system, or mark it `NOT RUN` with a reason.
4. Link each doc section to its AC IDs.
5. Record the result in `04-docs-demo.md`.

**Rules:** no internal class names in user docs. No claims not covered by a verified AC.

**Output schema**
```
docs_changed: [paths]
ac_coverage: AC-1 -> docs/... ; ...
examples: run | not-run (reason)
status: complete | blocked
```
