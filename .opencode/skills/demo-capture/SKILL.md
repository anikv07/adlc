---
name: demo-capture
description: Capture a walkthrough demo (screens or terminal plus narration script) from black-box runs of the verified system. Use during phase:docs for the release-review video.
---

# Demo capture

**Inputs:** verified ACs from `ac-traceability.md`, the black-box suite, a running environment (staging or local).

**Rules**
- The demo drives the system through its observable surface only. It must not be scripted from source code.
- Each demo scene maps to at least one `AC-*`. Scenes with no AC are not included.
- Do not record secrets or real customer data. Use seeded test data.

**Steps**
1. Write a scene list: `SCENE-<n>: <goal>, AC-<ids>, steps, expected visible result`.
2. Run the scenes as black-box steps and capture screen or terminal output.
3. Save media to `docs/adlc/<issue>-<slug>/demo/` as `walkthrough.mp4` (or `.gif` for short clips), plus `narration.md`.
4. Confirm each expected visible result matches the capture. If it does not, record the mismatch and set the scene to FAIL.
5. Record the scene table in `04-docs-demo.md`.

**Output schema**
```
scenes: SCENE-1 (AC-1,AC-2) PASS | FAIL ...
media: docs/adlc/<issue>-<slug>/demo/walkthrough.mp4
commit_under_test: <hash>
status: complete | blocked (reason)
```
