# Data-modeling invariants (multi-module SME platform)

Modules: CRM, marketing, documents, websites, AI receptionist, employee benefits, inventory, physical POS.

1. **Single owning domain per entity.** One module owns writes to an entity. Others read via its contract or events. Record the owner in the HLD and the contract.
2. **Tenant on every row.** `tenant_id` is part of every primary, unique, and dedupe key. Cross-tenant access is a test case.
3. **Idempotency keys** on every external, webhook, offline, and POS write. Use `templates/event-idempotency.md`.
4. **Explicit state transitions.** Each stateful entity lists allowed transitions. Invalid transitions are rejected and logged, not silently ignored.
5. **Auditability.** Accepted changes to business state write an append-only audit record. Inventory and payments use ledger entries.
6. **Money and quantities** are integers in minor units with a currency code. No floats.
7. **Time.** Store UTC plus source time and zone where events come from devices or offline clients.
8. **Migrations.** Expand → backfill → contract. Every migration in `db/migrations/` has a reviewed rollback or a stated reason it cannot roll back. Schema changes require `graphify-impact` and architect sign-off in the HLD.
9. **Contracts are versioned.** Breaking changes need a new version and a deprecation window. Contract files live in `contracts/<domain>/`.
10. **Graph edges are hypotheses.** Verify inferred dependencies against schema files and tests before relying on them.
