---
name: build-slice
description: Implement exactly one AC-* slice with unit and integration tests, and commit. Use during phase:build for each slice.
---

# Build one AC-* slice

**Inputs:** issue number, target `AC-<n>`, `02-hld.md`, the last verifier report (on retry), `rules/data-modeling.md`.

**Steps**
1. Read the AC and its HLD element. If the AC has no HLD element, stop and report a gap.
2. If the slice changes a schema, contract, or event shape, run `graphify-impact` first. Follow its decision.
3. Write or update the failing unit and integration tests for this AC.
4. Implement the smallest change that makes them pass.
5. Apply data-modeling checks: owning domain respected, idempotency key on any external or POS write, state transitions explicit, audit record written.
6. Run the full unit and integration suite. Fix regressions in this slice only.
7. Commit on branch `adlc/<issue>`: message `AC-<n>: <summary>` plus body with the AC text.
8. Update `ac-traceability.md` row for this AC to `implemented`. Do not set `verified`; the Verifier does that.

**Retry rule:** on verifier failure, read the report, reproduce with the observable surface (not the source), fix, and repeat. Count attempts. The dispatcher enforces the limit.

**Output schema**
```
slice: AC-<n>
commit: <hash>
tests: <added> added, <passing> passing
graph_check: none | <skill output ref>
status: implemented | blocked (reason)
```
