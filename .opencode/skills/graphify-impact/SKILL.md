---
name: graphify-impact
description: Query the Graphify knowledge graph to find dependencies, shared entities, and impact before changing schemas, contracts, or shared modules. Use in architect and builder work.
---

# Graphify impact check

Graph artifacts: `graphify-out/graph.json` (nodes and edges) and `graphify-out/GRAPH_REPORT.md` (summary). Both are caches, not authority.

**Assumption:** the `graphify` CLI is available on PATH. If it is not, fall back to `rg` over `contracts/`, `db/migrations/`, and imports, and record `graph: unavailable` in the output.

**Inputs:** the entity, contract, or module names being changed.

**Steps**
1. **Freshness.** If `graphify-out/` is missing or older than the last commit touching `src/`, `db/`, or `contracts/`, refresh it first: `graphify update .`. Record the commit hash the graph reflects.
2. **Find nodes** for each target by name, and list their in- and out-edges by type (imports, references, owns, writes, emits).
3. **Impact set.** Collect dependents within two hops. Group by owning domain.
4. **Verify.** Every edge you will rely on is `EXTRACTED` (static) or `INFERRED`. Treat `INFERRED` edges as hypotheses: confirm each against the schema file, a grep of the call site, or an existing test. Record `verified: <method>` or `unverified`.
5. **Decide.** If any dependent domain is outside the owning domain, require a contract change or a note in the HLD. If an unverified edge affects a schema, stop and add it to Gaps.

**Output schema**
```
graph_commit: <hash>   freshness: fresh | refreshed | unavailable
target: <entity or contract>   owner: <domain>
dependents: [domain/module ...]
edges:
  - from -> to (type, EXTRACTED|INFERRED) verified: <method> | unverified
decision: proceed | contract-change-required | blocked
```

**Done when:** the output schema is complete and no `unverified` edge affects a schema.
