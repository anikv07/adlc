# /adlc dispatch: deterministic routing

Core logic. The action is a pure function of: issue labels, gate marker, command comments, `adlc:applied` markers, lease comments, and the traceability file. No hidden state.

Invoked by `/adlc dispatch <issue>` (manual), `/adlc dispatch --sweep` (schedule), or a webhook adapter (issue and comment events).

## Ports (adapter implements)
- `tracker.snapshot(issue)`: labels, state, comments with markers, author permission for each command.
- `tracker.transition(issue, add[], remove[], marker)`: label change and gate marker in one call.
- `tracker.comment(issue, body, marker)`: marker is an HTML comment for lookup.
- `tracker.find(issue, marker_prefix)`: returns matching comments.
- `lease.claim(issue, run_id, ttl)` / `lease.release(issue, run_id)`.
- `runner.spawn(persona, issue, slice?, worktree)`: runs an OpenCode agent in an isolated worktree.

## Step 0: Dedupe (idempotency)
Event key `K`:
- command event → `issue#N:cmt:<comment_id>`
- webhook → `issue#N:dlv:<delivery_id>`
- sweep → `issue#N:sweep:<UTC-hour>`

If any comment contains `<!-- adlc:applied key=K -->` → **NOOP**.
Every action writes `<!-- adlc:applied key=K -->` in its result comment.

## Step 1: Validate command (command events only)
- Author permission check per `adapters/github-orca/commands-and-locks.md`. Fail → **NOOP** and comment "unauthorized" (no label change).
- Current gate = the single `hitl:*` label present (or none). Gate marker `<!-- adlc:gate id=<comment_id> gate=<label> -->` posted when the label was set.
- Command comment ID must be greater than the gate marker ID. Otherwise → **NOOP** (stale).
- If two or more `hitl:*` labels are set, or a command has no matching gate → `hitl:blocked` with a report.

## Step 2: Lease
- Live lease held by another run (not expired) → **NOOP**.
- Otherwise `lease.claim`. Lost the race (not the lowest-ID live lease) → release own lease, **NOOP**.

## Step 3: Decide
Labels are read as of snapshot. Rows are checked top to bottom; first match wins.

| # | Track | Labels | Trigger | Action | Result labels / markers |
|---|---|---|---|---|---|
| R0 | any | `phase:done` | any | NOOP | |
| R1 | any | no `phase:*` | any | Set track (default `feature`), `phase:discover`, run strategist | |
| R2 | feature, initiative | `phase:discover`, no `hitl:*` | spec incomplete | run strategist (attempt counter +1) | attempts > 3 → `hitl:blocked` |
| R3 | feature, initiative | `phase:discover`, no `hitl:*` | spec complete | gate | `+hitl:spec-review` |
| R4 | feature | `hitl:spec-review` | `/approve` | advance | `-hitl:spec-review`, `phase:architect` |
| R4h | hotfix | `hitl:spec-review` | `/approve` | advance | `-hitl:spec-review`, `phase:build` |
| R4i | initiative | `hitl:spec-review` | `/approve` | create child feature issues from `01-research.md` | `-hitl:spec-review`, `phase:build` (waiting on children) |
| R5 | feature, initiative | `hitl:spec-review` | `/revise` | strategist revises, revision +1 | revisions > 5 → `hitl:blocked`; else re-gate `hitl:spec-review` |
| R6 | any | `hitl:spec-review` | `/reject` | close as not planned | `adlc:rejected`, `phase:done` |
| R7 | feature | `phase:architect`, no `hitl:*` | HLD incomplete | run architect | |
| R8 | feature | `phase:architect`, no `hitl:*` | HLD complete | gate | `+hitl:hld-review` |
| R9 | feature | `hitl:hld-review` | `/approve` | advance | `-hitl:hld-review`, `phase:build` |
| R10 | feature | `hitl:hld-review` | `/revise` | architect revises; revision +1 | > 5 → `hitl:blocked`; else re-gate |
| R11 | feature | `hitl:hld-review` | `/reject` | back to spec | `-hitl:hld-review`, `phase:discover`, `+hitl:spec-review` |
| R12 | feature, hotfix | `phase:build`, no `hitl:*` | AC not yet verified | one slice: builder → verifier | pass → mark `verified`; fail → attempt +1 (> limit → `hitl:blocked`; limit 3 feature, 2 hotfix) |
| R13 | feature, hotfix | `phase:build`, no `hitl:*` | all AC verified | advance | `phase:docs` (feature) or `phase:release` (hotfix) |
| R14 | feature | `phase:docs`, no `hitl:*` | docs and demo incomplete | builder prod-docs, then verifier demo-capture | |
| R15 | feature | `phase:docs`, no `hitl:*` | docs and demo complete | advance | `phase:release`, `+hitl:release-review` |
| R16 | hotfix | `phase:build` with hotfix AC verified and graph impact flagged | schema or contract change | route to architect | `phase:architect` |
| R17 | any | `phase:release`, no `hitl:*` | release guard not run | run release-guard | |
| R18 | any | `hitl:release-review` | `/approve` | release-guard; PASS → merge and close | PASS → `phase:done`; FAIL → `hitl:blocked` with report |
| R19 | any | `hitl:release-review` | `/reject` | back to build with reason | `-hitl:release-review`, `phase:build` |
| R20 | initiative | `phase:build`, no `hitl:*` | children not all `phase:done` | NOOP (sweep reports progress) | |
| R21 | initiative | `phase:build`, no `hitl:*` | all children `phase:done` | advance | `phase:release`, `+hitl:release-review` |
| R22 | any | `hitl:blocked` | `/unblock` | resume at the gate or phase in the last `adlc:blocked` marker | `-hitl:blocked` |
| R23 | any | `hitl:blocked` | no command | NOOP | |
| R99 | any | none of the above | any | `hitl:blocked` with "unmatched state" report | |

Rules:
- Label transitions and the gate marker are written together. Labels are the commit point. A crash before the transition repeats the same decision on the next run.
- Runner work (agent steps) writes artifacts and traceability before the transition. Re-running an incomplete step is safe because each step is idempotent on its artifact.
- Sweep processes issues with an open `phase:*` label, at most 5 at a time.

## Step 4: Record and release
- Post a result comment with `<!-- adlc:applied key=K -->` and a link to the artifact.
- `lease.release`.

## Worked example
1. Human writes `/approve` on issue #42 in `hitl:spec-review`. Comment id 9001. Gate marker id is 8800. 9001 > 8800 → valid.
2. Webhook delivery and sweep both fire. Both have key `K=issue#42:cmt:9001`. The first run posts the applied marker. The second sees it → NOOP.
3. If the sweep runs first, it claims the lease, applies R4, and releases. The webhook run then sees `phase:architect` and no gate. R7 needs a run, so it would start architect. Only the lease makes that safe: a second run must claim a lease before executing R7.
