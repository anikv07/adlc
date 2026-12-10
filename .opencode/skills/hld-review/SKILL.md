---
name: hld-review
description: Author the HLD (02-hld.md), run the data-modeling and graphify check, and handle /revise rounds. Use during phase:architect and hitl:hld-review.
---

# HLD authoring and revision

**Inputs:** `01-research.md` (approved), `.opencode/templates/02-hld.md`, `rules/data-modeling.md`, graph report (via `graphify-impact`).

**Steps (first draft)**
1. Map every `AC-*` to a design element. Unmapped AC → list under `## Gaps`.
2. Identify the owning domain of every entity touched. Shared entities need a contract owner.
3. Run `graphify-impact` for every touched schema, contract, or shared entity. Record the impact list.
4. Fill the data-modeling checklist (idempotency keys, state transitions, audit trail, migration strategy).
5. Draft contracts in `contracts/` (OpenAPI, JSON Schema, or event schema). Contracts are the black-box surface.
6. Post a gate summary: decisions, risks, open questions. Link the HLD.

**Steps (`/revise` round)**
1. Read the revision comment. Restate each requested change in one line in the HLD's `## Revision log`.
2. Apply changes. If a change touches an entity owner or contract, rerun the impact check.
3. Increment the revision counter in the gate summary. If it is above 5, do not continue; the dispatcher will set `hitl:blocked`.
4. Re-gate by posting the updated summary.

**Output schema**
```
## Design
## AC coverage  | AC-ID | element | 
## Data model   (owner, keys, states, audit, migration)
## Graphify impact  (edges verified / hypothesized, with check method)
## Contracts       (paths)
## Gaps
## Revision log   (round, request, change)
```

**Done when:** every AC is covered or listed under Gaps, and the impact check is recorded.
