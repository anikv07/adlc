# Track: hotfix (narrow, fast path)

Use for a production defect with a known, narrow fix. Ceremony is minimal, but the invariants do not change.

## Phases

### 1. Triage spec (`phase:discover` → `phase:build`)
- Strategist writes a short `01-research.md`: root cause, impact, and 1–3 `AC-*` (regression plus fix).
- No competitive section needed. No `hitl:spec-review` gate by default. Add it if the fix changes behavior users can see.

### 2. Build & Verify (`phase:build`), autonomous
- Same slice loop as feature track.
- Graphify impact check is required (`graphify-impact` skill). If it flags a schema or contract change, route to architect (rule R16 in `dispatch.md`) and treat as a feature.

### 3. Release (`phase:release`)
- Operator runs `release-guard`. Gate: `hitl:release-review`, always.
- Docs: a changelog entry in `04-docs-demo.md`. No demo video needed unless it changes user-visible workflows.

## Limits
- Hotfix attempt limit: 2 per slice (tighter than feature).
- Anything that grows beyond 3 AC, or requires a new entity or contract, moves to `track:feature`. Change the track label and restart at `phase:discover`. Keep the same issue.
