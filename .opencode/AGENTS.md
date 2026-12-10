# ADLC Core Principles (v0.1)

Portable core. GitHub and Orca specifics live only in `.opencode/adapters/github-orca/`.
Core files must not mention `gh`, labels by API, or Orca commands.

## 1. Authority
- The GitHub Issue is the single source of lifecycle state: `track:*`, `phase:*`, `hitl:*`, gate markers, command comments, `AC-*` IDs.
- Heavy artifacts live in git under `docs/adlc/<issue>-<slug>/` (`01-research.md` … `05-release.md`, `ac-traceability.md`, `evidence/`, `demo/`). The issue links them; never duplicate their content into comments.
- No local state files are authoritative. Caches (`graphify-out/`, worktrees, logs) are disposable.

## 2. Structure
- **Phases** (`playbooks/`): what happens, rules, exit proof.
- **Personas** (`agents/`): cognitive lens, write/tool limits, skill allowlist. No SOP text.
- **Principles** (this file + `rules/`): non-negotiable invariants.
- **Skills** (`skills/*/SKILL.md`): stateless procedures with inputs and output schema.

## 3. Tracks
Route by `track:` label. Default `track:feature`.
- `track:initiative`: multi-feature strategy; decomposes into child feature issues.
- `track:feature`: full lifecycle.
- `track:hotfix`: skips discovery/HLD unless graph impact flags a schema or contract change.

## 4. Phases and exit proof

| Phase label | Owner persona | Exit proof |
|---|---|---|
| `phase:discover` | strategist | `01-research.md`: competitive differentiation, user stories, `AC-*` list, all sections filled |
| `phase:architect` | architect | `02-hld.md`: design, data-model check, graphify impact, contracts drafted |
| `phase:build` | builder + verifier | Every `AC-*` is `verified` in `ac-traceability.md` with evidence |
| `phase:docs` | builder + verifier | `04-docs-demo.md`: production docs complete, demo captured from black-box run |
| `phase:release` | operator | `05-release.md`: release-guard PASS |
| `phase:done` | operator | Issue closed |

## 5. HITL gates
Exactly three human gates, plus `hitl:blocked` for breaker trips:
- `hitl:spec-review`: user stories and competitive differentiation (also initiative strategy).
- `hitl:hld-review`: HLD, with `/revise` loops until `/approve`.
- `hitl:release-review`: tests passing, production docs, walkthrough video.
- `hitl:blocked`: a circuit breaker tripped. Resume with `/unblock`.

Commands `/approve`, `/revise`, `/reject`, `/unblock` count only if:
1. The author is authorized (adapter rule).
2. The comment is newer than the current gate marker. Stale commands are ignored.

Build and Docs run autonomously slice by slice. Do not ask for micro-approvals.

## 6. Circuit breakers
- Per `AC-*` slice: 3 build attempts. Then `hitl:blocked`.
- Per gate: 5 `/revise` rounds. Then `hitl:blocked`.
- Lease TTL: 30 minutes; heartbeat while working.
- Any unexpected state (conflicting labels, missing artifact) → `hitl:blocked` with a report. Never guess.

## 7. Engineering invariants
- **Traceability:** every `AC-*` maps 1:1 to a test verdict and evidence file. An AC without evidence is not done.
- **Black-box verifier:** the Verifier never reads `src/` or implementation internals. It tests from `AC-*`, contracts, and observable behavior. See `agents/verifier.md`.
- **Graphify before contracts:** before changing a schema, API contract, or event shape, run the `graphify-impact` skill. Inferred graph edges are hypotheses until checked against schemas and tests.
- **Data modeling:** follow `rules/data-modeling.md`: single owning domain per entity, idempotency keys on external, offline, and POS events, auditable state transitions, expand/contract migrations.
- **Release:** no merge or release without `hitl:release-review` approval. No force-push. No secrets in git.
- **Separation of duties:** the Builder cannot edit `tests/blackbox/**`. The Verifier cannot edit `src/**`.

## 8. Autonomy boundaries
- Agents act only through their persona permissions.
- Anything outside the persona's scope → stop and post a `hitl:blocked` report.
- Keep changes to one `AC-*` slice per commit.
