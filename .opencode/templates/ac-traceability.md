# AC traceability: <issue #> <title>

Rule: one row per `AC-*`. Verdict comes only from black-box evidence. Status values: `pending`, `implemented`, `verified`, `failed`.

| AC | Story | Surface | Status | Black-box test | Evidence | Commit under test | Attempts |
|---|---|---|---|---|---|---|---|
| AC-1 | US-1 | API POST /x | pending | tests/blackbox/ac-1.spec.* | evidence/AC-1.md | | 0 |

Checks:
- [ ] Every `AC-*` in `01-research.md` has a row.
- [ ] Every `verified` row has an evidence file with PASS.
- [ ] Every evidence file maps to exactly one row.
- [ ] Attempts ≤ limit (feature 3, hotfix 2).
