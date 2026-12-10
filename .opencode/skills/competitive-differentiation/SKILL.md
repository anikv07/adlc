---
name: competitive-differentiation
description: Produce a sourced competitive differentiation section for 01-research.md. Use during phase:discover.
---

# Competitive differentiation

**Inputs:** issue body, product context, the list of competitors or alternatives (from the issue or ask via the gate).

**Steps**
1. List 3–5 alternatives: direct competitors, incumbent tools, and "do nothing / spreadsheet".
2. For each, record one-line capability and the gap this feature addresses. Cite a URL or doc you checked.
3. State our differentiation as 1–3 claims. Each claim needs: the capability, the evidence, and the user it matters to.
4. Mark any claim without a checked source as `ASSUMPTION` and name who should confirm it.
5. Write the section into `docs/adlc/<issue>-<slug>/01-research.md` under `## Competitive differentiation`.

**Output schema**
```
## Competitive differentiation
| Alternative | Capability | Gap addressed | Source |
| ... |
Differentiation claims:
- CLAIM-1: <claim> | evidence: <url or doc> | user: <who> | status: VERIFIED | ASSUMPTION
```

**Done when:** every claim has a status, and every ASSUMPTION has an owner.
