---
name: release-guard
description: Verify release readiness (all AC verified, full suite green, docs and demo complete, no open blockers) and write 05-release.md. Use during phase:release before hitl:release-review.
---

# Release guard

**Inputs:** issue number, `ac-traceability.md`, `04-docs-demo.md`, CI status for the release commit, template `.opencode/templates/05-release.md`.

**Checks (all must pass; record each)**
1. **AC coverage:** every `AC-*` is `verified`, and each has an evidence file that exists and says PASS.
2. **Test suites:** unit, integration, and black-box suites green on the release commit. Record the commit hash.
3. **Docs:** `04-docs-demo.md` complete; every doc example is `run`, or has an accepted reason.
4. **Demo:** media exists and every scene is PASS.
5. **Data model:** `02-hld.md` impact section has no `unverified` edges affecting schemas. Migrations have an expand/contract plan and a rollback note.
6. **Blockers:** no open `hitl:blocked` history without resolution, no open revision requests.
7. **Traceability:** every AC appears in the matrix with one row. No orphan evidence files.

**Steps**
1. Run each check. Record PASS or FAIL with the evidence link.
2. Write `05-release.md`. Post a summary comment on the issue with the verdict and a link.
3. PASS → apply `hitl:release-review` (the dispatcher handles the transition). FAIL → report, and the dispatcher sets `hitl:blocked`.

**Never** approve or merge here. Human `/approve` at `hitl:release-review` is the only release authority.

**Output schema**
```
release_commit: <hash>
checks: {ac_coverage: PASS|FAIL, suites: PASS|FAIL, docs: ..., demo: ..., data_model: ..., blockers: ..., traceability: ...}
verdict: PASS | FAIL
report: docs/adlc/<issue>-<slug>/05-release.md
```
