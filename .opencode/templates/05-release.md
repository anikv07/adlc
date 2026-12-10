# 05 Release: <issue #> <title>

Gate: hitl:release-review  ·  Release commit: <hash>  ·  Guard verdict: PASS | FAIL

| Check | Result | Evidence |
|---|---|---|
| AC coverage (all verified) | | [ac-traceability.md](ac-traceability.md) |
| Unit, integration, black-box green | | 03-build-verify.md |
| Production docs complete | | 04-docs-demo.md |
| Demo walkthrough complete | | demo/ |
| Data model: no unverified schema edges, migration plan, rollback | | 02-hld.md |
| No unresolved blocks or revisions | | issue timeline |
| Traceability: one row per AC, no orphan evidence | | |

Human approval: `/approve` by <user> on <date> (recorded by dispatcher).
