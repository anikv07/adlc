# Event and POS idempotency checklist

Apply to any external, webhook, offline-sync, or POS write. Answer every line; "N/A" needs a reason.

- [ ] **Source identity:** `(source_id, source_seq)` or equivalent. For POS devices: `(device_id, local_txn_seq)`. For webhooks: provider event ID.
- [ ] **Dedupe key** is unique-indexed in the owning domain's store. Duplicate → return the original result, do not re-apply.
- [ ] **Client time vs server time:** store `occurred_at` (device or source), `received_at` (server), and `tz`. Never order by received time alone for offline events.
- [ ] **Out-of-order tolerance:** state machine accepts events in any order, or rejects with a documented reason and holds for replay.
- [ ] **Replay test:** the black-box suite replays the same event twice and asserts a single effect.
- [ ] **Offline queue:** client retries use the same key; the server's response for an existing key is stable.
- [ ] **Money and quantities:** integer minor units plus currency. Inventory moves are ledger entries, not overwritten counts.
- [ ] **Audit:** each accepted event writes an immutable audit row with actor, source, key, before/after state.
- [ ] **Conflict policy:** documented per entity (last-write-wins is not allowed for inventory or payments).
- [ ] **Tenant scope:** every key includes `tenant_id`; a cross-tenant replay is rejected.
