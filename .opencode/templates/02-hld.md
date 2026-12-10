# 02 High-level design: <issue #> <title>

Gate: hitl:hld-review  ·  Revision: 0  ·  Graph commit: <hash>

## Design
<components, data flow, boundaries>

## AC coverage
| AC | Design element | Contract / entity |
|---|---|---|

## Data model
- Owning domain per entity: <entity> → <domain>
- Keys and idempotency: <see .opencode/templates/event-idempotency.md>
- State transitions: <entity: state → state (trigger, actor)>
- Audit trail: <what is recorded, where, append-only?>
- Migration: expand → backfill → contract. Rollback: <how>

## Graphify impact
| Target | Owner | Dependents | Edges verified | Decision |
|---|---|---|---|---|

## Contracts
- <path under contracts/>

## Risks
## Gaps (unmapped ACs, unverified edges)

## Revision log
| Round | Request | Change | Impact re-checked |
|---|---|---|---|
