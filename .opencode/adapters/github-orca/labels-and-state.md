# Labels and state (GitHub is the authority)

## Label set
| Kind | Labels | Rule |
|---|---|---|
| Track | `track:initiative`, `track:feature`, `track:hotfix` | Exactly one. Default `track:feature` set by R1. |
| Phase | `phase:discover`, `phase:architect`, `phase:build`, `phase:docs`, `phase:release`, `phase:done` | Exactly one at a time. |
| HITL gate | `hitl:spec-review`, `hitl:hld-review`, `hitl:release-review`, `hitl:blocked` | At most one. Two or more → `hitl:blocked` with report. |
| Outcome | `adlc:rejected` | Set on `/reject` at spec gate. |

Create these with `gh label create` once. Colors are cosmetic.

## Gate marker
Every time a `hitl:*` label is set (including `hitl:blocked`), the adapter posts:

```
<!-- adlc:gate id=<this_comment_id> gate=<label> -->
```

The command validity check compares command comment IDs to this marker's ID. Because GitHub comment IDs are monotonically increasing, a newer command is always greater.

## Transition procedure (commit point)
1. Compute the transition from `dispatch.md`.
2. Apply labels in one `gh api` call where possible (`PATCH /issues/{n}` with `labels` = full desired set). Setting the full set is idempotent. Do not chain add/remove calls.
3. Post the gate marker comment when a gate is set. Its ID is then the new gate baseline.
4. Post `<!-- adlc:applied key=K -->` on the result comment.

If step 2 succeeds and step 3 fails, the next run sees a gate with no marker and posts the marker before doing anything else. This is the only self-healing path: it never re-runs a gate action.

## Blocked marker
When setting `hitl:blocked`, also post `<!-- adlc:blocked resume=<phase-or-gate> -->`. `/unblock` reads `resume` to restore the prior state. Without it, `/unblock` does nothing and posts a report.

## Artifacts
Issue body links to `docs/adlc/<issue>-<slug>/`. Each gate comment links to the artifact it reviews, at a specific commit SHA, so reviewers approve a fixed version.
