---
name: spec-acceptance-criteria
description: Author user stories and numbered AC-* acceptance criteria in 01-research.md. Use during phase:discover.
---

# Spec and AC-* authoring

**Inputs:** issue body, competitive section (if feature/initiative), template `.opencode/templates/01-research.md`.

**Steps**
1. Write 1–5 user stories: `As <role>, I <action>, so that <outcome>.`
2. Derive ACs. Each AC is numbered `AC-<n>` (unique within the issue, never reused). Use Given/When/Then.
3. Check each AC: **observable** (API, UI, CLI, simulator, or event), **testable without implementation knowledge**, and **single-outcome**. Split compound ACs.
4. For each AC, name the observable surface (endpoint, screen, event name, or command). No internal class or table names unless they are part of a published contract.
5. Add `## Out of scope` and `## Open questions`. Open questions block the gate if they affect an AC.
6. Post the AC list to the issue as a summary table that links to the file.

**Output schema**
```
## User stories
- US-1: As ..., I ..., so that ...
## Acceptance criteria
| ID | Story | Given / When / Then | Observable surface |
| AC-1 | US-1 | ... | API POST /x |
## Out of scope
## Open questions
```

**Done when:** every AC has an ID, a surface, and no open question blocks it.
