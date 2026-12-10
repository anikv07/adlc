# ADLC for OpenCode

ADLC (Agentic Development Life Cycle) is a set of OpenCode agents, skills, and playbooks that move a feature from a GitHub Issue through spec, design, build, docs, and release.

- GitHub Issues hold all workflow state: phase, gates, commands, and acceptance-criteria IDs.
- Git holds the artifacts: spec, design, evidence, and demo media.
- Humans approve at three gates. Agents run the build and docs phases slice by slice.

**Status: v0.1.** This is a specification plus agent prompts. There is no executable dispatcher yet. The `operator` agent runs `/adlc dispatch` by following `.opencode/playbooks/dispatch.md`. It has not been run against a live repository. No license is specified yet.

## Lifecycle

| Phase | Label | Owner | Exit proof | Gate after |
|---|---|---|---|---|
| Discover & Specify | `phase:discover` | strategist | `01-research.md`: user stories, competitive differentiation, numbered `AC-*` | `hitl:spec-review` |
| Architect | `phase:architect` | architect | `02-hld.md`: every AC mapped, data-model check, graph impact, contracts drafted | `hitl:hld-review` |
| Build & Verify | `phase:build` | builder, verifier | every `AC-*` `verified` with black-box evidence | none |
| Docs & Demo | `phase:docs` | builder, verifier | production docs; walkthrough recorded from black-box runs | none |
| Release | `phase:release` | operator | `05-release.md` with release-guard PASS | `hitl:release-review` |

Tracks (set with a `track:*` label, default `track:feature`):

- `track:feature`: all five phases.
- `track:initiative`: strategy only. Approval creates one child feature issue per proposed feature. Each child runs the feature track.
- `track:hotfix`: short triage spec, then build, then the release gate. Skips the design phase unless the graph impact check flags a schema or contract change.

## Human gates and commands

| Label | Meaning |
|---|---|
| `hitl:spec-review` | Review user stories and differentiation (initiative: strategy) |
| `hitl:hld-review` | Review the design. `/revise` loops until `/approve` |
| `hitl:release-review` | Review passing suites, docs, and demo before release |
| `hitl:blocked` | A circuit breaker tripped. Resume with `/unblock` |

Commands are the first line of a comment on the issue. Bot comments are ignored.

| Command | Valid at | Effect |
|---|---|---|
| `/approve` | any review gate | Advance to the next phase |
| `/revise <text>` | spec or HLD gate | Agent applies the change and re-gates |
| `/reject <reason>` | any review gate | Spec gate: close as not planned. HLD gate: return to spec. Release gate: return to build |
| `/unblock` | `hitl:blocked` | Resume at the point recorded in the blocked marker |

A command counts only if its comment is newer than the gate marker that opened the current gate. Older commands are ignored, so a stale approval cannot carry over to a new gate.

## Operator commands

Run these in OpenCode with the `operator` agent (the `/adlc` command selects it):

- `/adlc dispatch <issue>`: one decision cycle for one issue. Repeat it, or let the sweep continue the work.
- `/adlc dispatch --sweep`: every open issue with a `phase:*` label, five at a time.
- `/adlc status <issue>`: read-only. Shows track, phase, gate, and verified AC count.

## Repository layout

```
.opencode/
  AGENTS.md                    core principles: authority, invariants, HITL rules
  agents/                      personas: permission rules and skill allowlists
  skills/<name>/SKILL.md       stateless procedures with inputs and output schemas
  playbooks/                   feature, initiative, hotfix tracks; dispatch decision table
  adapters/github-orca/        GitHub labels, commands, leases; Orca bot notes
  commands/adlc.md             /adlc entry point
  rules/data-modeling.md       schema, contract, and event invariants
  templates/                   artifact templates for docs/adlc/
```

Core files are portable. Only `adapters/github-orca/` knows about GitHub labels, `gh`, or Orca. To use another tracker, implement the ports listed in `playbooks/dispatch.md`.

## Setup

Requirements: OpenCode, GitHub CLI authenticated to the target repository, and permission to create labels and repository variables. Orca is optional.

1. **Create the labels.** Adding a label that does not exist fails, so create these first:

   ```sh
   for l in track:initiative track:feature track:hotfix \
     phase:discover phase:architect phase:build phase:docs phase:release phase:done \
     hitl:spec-review hitl:hld-review hitl:release-review hitl:blocked adlc:rejected; do
     gh label create "$l" --force
   done
   ```

2. **Set the approvers.** Comma-separated GitHub usernames allowed to run `/approve`, `/revise`, `/reject`, and `/unblock`:

   ```sh
   gh variable set ADLC_APPROVERS --body "alice,bob"
   ```

   `/approve` at `hitl:release-review` also requires repository permission `admin` or `maintain`.

3. **Load the core principles.** OpenCode reads the root `AGENTS.md` and any files listed under `instructions`. It does not read `.opencode/AGENTS.md` by default. Add an `opencode.jsonc` at the repository root:

   ```jsonc
   {
     "$schema": "https://opencode.ai/config.json",
     "instructions": [".opencode/AGENTS.md"]
   }
   ```

4. **Scheduling (optional).** Run `/adlc dispatch --sweep` on a timer and forward `issues` and `issue_comment` webhooks to `/adlc dispatch <n>`. The repository has no scheduler config. See `adapters/github-orca/orca-bot.md`.

## Running a feature

1. Create an issue describing the feature. Add `track:feature` if you want to be explicit.
2. Run `/adlc dispatch <n>`. The dispatcher sets `phase:discover`, runs the strategist, and sets `hitl:spec-review`. The gate comment links `01-research.md` at a specific commit.
3. Review the spec. Reply `/revise <what to change>` or `/approve`.
4. After approval, the architect writes `02-hld.md` and the gate `hitl:hld-review` opens. Same review loop.
5. Build and docs run without gates. Check progress with `/adlc status <n>`. Slices that fail three times (two for hotfix) move the issue to `hitl:blocked` with a report.
6. At `hitl:release-review`, review `05-release.md`, the suite results, the docs, and the walkthrough. Reply `/approve` to merge and close.

## Artifacts

All under `docs/adlc/<issue>-<slug>/` on the feature branch `adlc/<issue>`:

```
01-research.md        user stories, differentiation, AC-* list, open questions
02-hld.md             design, data model, graph impact, revision log
03-build-verify.md    slice log, suite results
04-docs-demo.md       doc coverage, demo scene table
05-release.md         release-guard checks and verdict
ac-traceability.md    one row per AC-*: status, test, evidence, attempts
evidence/AC-<n>.md    black-box command, observed output, verdict
demo/                 walkthrough media and narration
```

API contracts live in `contracts/<domain>/`. Templates in `.opencode/templates/` show the expected structure of each file.

## Guardrails

- **Idempotency.** Every event has a key: webhook delivery ID, comment ID, or sweep hour. A completed action leaves an `adlc:applied` marker. A duplicate event finds the marker and does nothing.
- **Leases.** A run posts a lease comment that expires after 30 minutes and heartbeats at 20. Among live leases, the lowest comment ID wins. Losers delete their lease and exit.
- **Commit point.** Labels are the commit point. A transition writes the full label set in one call, then posts the gate marker. If the marker is missing, the next run posts it before doing anything else.
- **Circuit breakers.** Three build attempts per AC slice (two for hotfix). Five `/revise` rounds per gate. Any unexpected state becomes `hitl:blocked` with a report.
- **Separation of duties.** The builder cannot edit `tests/blackbox/**` or the spec, design, or traceability files. The verifier cannot edit `src/**` and its permissions deny reads of `src/`.
- **Git hygiene.** No force-push. Secrets stay out of the repository.

## Data modeling and graph checks

- `rules/data-modeling.md` sets the invariants: one owning domain per entity, a tenant key on every row, idempotency keys on external, POS, and offline writes, explicit state transitions, append-only audit records, integer minor units for money, and expand-contract migrations.
- `templates/event-idempotency.md` is a checklist for POS and offline events.
- Before changing a schema or contract, the architect and builder run the `graphify-impact` skill. It reads `graphify-out/graph.json` and `GRAPH_REPORT.md`. Inferred graph edges are treated as hypotheses and checked against schemas and tests.

## Limitations

- **Agent-executed logic.** The dispatch table, leases, and idempotency rules are instructions for an LLM agent. They are not enforced by code. A deviation is possible. Testing them against a scratch repository is the first thing to do.
- **Permissions are not a sandbox.** Permission rules restrict tool calls. An allowed shell command can still read files. For a hard guarantee that the verifier cannot see `src/`, run it in a worktree without `src/`. This setup is described but not automated.
- **Orca integration is described, not built.** Check Orca commands with `orca skills get orca-cli` on the installed version before use.
- **Graphify is assumed.** The skill expects the `graphify` CLI and falls back to `rg` when it is missing. The CLI is not installed in this repository's environment.
- **Not end to end tested.** The templates, playbooks, and permissions were checked for syntax and cross-references only.

## Customizing

- Permissions: edit the `permissions` list in `.opencode/agents/*.md`. The last matching rule wins.
- Phases and gates: change `playbooks/dispatch.md` and the matching track playbook together. Keep the labels in sync with the setup step.
- Domains: the list in `templates/domain-contract.md` is a starting set. Replace it with your modules.

## License

None specified.
