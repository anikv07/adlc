---
name: black-box-verify
description: Write and run black-box tests from AC-* and contracts only, record a per-AC verdict with evidence, and update the traceability matrix. Use during phase:build (Verifier).
---

# Black-box verification and AC traceability

**Inputs:** issue number, target `AC-<n>` (or all ACs in docs phase), `01-research.md`, `contracts/`, the running system's observable surface (URL, CLI, simulator). Template: `.opencode/templates/ac-traceability.md`.

**Forbidden inputs:** `src/`, implementation files, unit tests, and internal schemas not in `contracts/`. If required, stop and post a `hitl:blocked` report.

**Steps**
1. Read the AC. Write a black-box test named `AC-<n>: <short name>` under `tests/blackbox/`. The test uses only the observable surface.
2. Include a positive case, a negative case, and one idempotency or replay case when the AC involves writes, events, or POS or offline input.
3. Run the black-box suite with `pnpm blackbox --grep "AC-<n>"` or the project equivalent. Record the exact command.
4. Write evidence to `docs/adlc/<issue>-<slug>/evidence/AC-<n>.md`: command, input, observed output (trimmed), verdict `PASS` or `FAIL`, timestamp, and commit under test.
5. Update the matrix row: `verified` on PASS (with evidence link), `failed` on FAIL (with first failing assertion).
6. On FAIL, do not change the assertion. Return the failure report for the builder. Retries are counted by the dispatcher.

**Traceability rule:** one `AC-*` maps to one matrix row and one evidence file. Multiple tests per AC are allowed; the verdict is the AND of all of them.

**Output schema**
```
ac: AC-<n>
verdict: PASS | FAIL
evidence: docs/adlc/<issue>-<slug>/evidence/AC-<n>.md
command: <exact command>
commit_under_test: <hash>
failure: <first failing assertion> | none
```
