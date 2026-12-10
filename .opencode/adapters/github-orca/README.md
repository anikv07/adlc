# Adapter: GitHub Issues + Orca

Implements the core ports in `playbooks/dispatch.md` on GitHub and Orca. Core files never reference this adapter's details.

| Core port | GitHub implementation | Orca implementation |
|---|---|---|
| `tracker.snapshot / transition / comment / find` | Issues API, labels, issue comments with HTML markers | none |
| `lease.claim / release` | lease marker comments (see `commands-and-locks.md`) | none |
| `runner.spawn` | none | Orca worktree per issue, OpenCode agent run inside it |
| Event source | webhook (`issues`, `issue_comment`) and scheduled sweep | Orca automation or the same webhook forwarder |

## Files
- `labels-and-state.md`: the canonical label set and transition rules.
- `commands-and-locks.md`: command parsing, authorization, leases, idempotency.
- `orca-bot.md`: how Orca runs workers and triggers dispatch.

## Setup (one time per repo)
1. Create the labels in `labels-and-state.md`. Missing labels cause `hitl:blocked` with "unmatched state".
2. Set repo variable `ADLC_APPROVERS` to a comma-separated list of GitHub users or teams allowed to run `/approve`, `/reject`, `/unblock`. Only `admin` or `maintain` users may approve at `hitl:release-review`.
3. Grant the bot token `issues: write` and `contents: write` (for `adlc/<issue>` branches).
4. Point the webhook at the Orca forwarder and enable the sweep schedule (e.g., every 15 minutes).

## Gaps and assumptions
- Repo variables and team membership for approvers are assumed to exist. If the org uses CODEOWNERS instead, change the authorization check in `commands-and-locks.md`.
- The exact OpenCode non-interactive invocation and the Orca automation config format should be verified against the installed versions (`opencode run --help`, the `orca-cli` guide). Do not hard-code flags from this document without checking.
