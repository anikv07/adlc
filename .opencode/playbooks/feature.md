# Track: feature (full lifecycle)

Use for new capability or behavior change that touches more than one module or needs a design review.

## Phases

### 1. Discover & Specify (`phase:discover`)
- Owner: strategist. Skills: `competitive-differentiation`, `spec-acceptance-criteria`.
- Work: user stories, competitive differentiation, `AC-*` list.
- Exit proof: `01-research.md` complete; every `AC-*` is testable and observable; no open `TBD`.
- Gate: `hitl:spec-review`.

### 2. Architect (`phase:architect`)
- Owner: architect. Skills: `hld-review`, `graphify-impact`.
- Work: HLD, data model check, contracts drafted in `contracts/`, impact list.
- Exit proof: `02-hld.md` complete, including the data-modeling checklist and graphify impact section.
- Gate: `hitl:hld-review`. `/revise` loops until `/approve`.

### 3. Build & Verify (`phase:build`), autonomous
- Per `AC-*` slice, in order:
  1. Builder implements the slice (`build-slice`), writes tests in `tests/`, commits.
  2. Verifier writes black-box tests from the AC and contracts only (`black-box-verify`), runs them, writes evidence.
  3. Pass → mark `verified` in `ac-traceability.md`. Fail → builder retries with the verifier's report (max 3 attempts total).
- Exit proof: `ac-traceability.md` has every `AC-*` `verified` with an evidence path. Full suite green.

### 4. Docs & Demo (`phase:docs`), autonomous
- Builder runs `prod-docs`. Verifier runs `demo-capture` against the running system.
- Exit proof: `04-docs-demo.md` complete; demo media in `docs/adlc/<issue>/demo/`; demo derived from black-box runs only.

### 5. Release (`phase:release`)
- Operator runs `release-guard`. Writes `05-release.md`.
- Gate: `hitl:release-review`. `/approve` → merge and close. `/reject` → back to build with reason.
- Exit proof: release-guard PASS plus human approval.

## Circuit breakers
Per the core rules in `AGENTS.md` §6. Breaker trip → `hitl:blocked` with a report that names the failing AC, the last error, and the attempts made.
