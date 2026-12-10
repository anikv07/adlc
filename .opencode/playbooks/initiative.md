# Track: initiative (strategy and decomposition)

Use for a multi-feature goal, such as a new module or a cross-domain product change. Initiatives do not write code. Their child features do.

## Phases

### 1. Discover & Specify (`phase:discover`)
- Owner: strategist. Skills: `competitive-differentiation`, `spec-acceptance-criteria`.
- Work: market and competitive differentiation, a set of user stories, and a proposed list of child features. Each child feature has an `AC-*` draft at a high level, not a full spec.
- Exit proof: `01-research.md` with a `## Child features` section. Each child has a name, scope, and dependency notes.
- Gate: `hitl:spec-review`. This is the strategy gate.

### 2. Build (`phase:build`), delegated
- On `/approve`, the adapter creates one issue per child feature with `track:feature`, linked back to the initiative. Each child runs `playbooks/feature.md`.
- The initiative stays in `phase:build` with no HITL label. The sweep reports child progress.
- Exit proof: every child issue is `phase:done`.
- Children that depend on each other are sequenced by the dependency notes. Two children may not both edit the same owning domain at once. The architect checks this in the child HLDs.

### 3. Release (`phase:release`)
- Operator writes an initiative-level `05-release.md` that links child releases. Gate: `hitl:release-review`.

## Rules
- Strategy gate is the only place the initiative's scope can change. Changing child scope means a `/revise` at the strategy gate or a new child issue.
- A child that gets `hitl:blocked` does not block siblings unless it is listed as a dependency.
