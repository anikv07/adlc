# Orca bot integration (thin)

Orca provides isolated worktrees, runs agents in them, and triggers dispatch. Orca holds no lifecycle state. Anything Orca knows about an issue can be rebuilt from GitHub.

## Responsibilities
- **Trigger:** forward `issues` and `issue_comment` webhooks to `/adlc dispatch <n>`. Run `/adlc dispatch --sweep` on a schedule.
- **Worktrees:** one worktree per issue, on branch `adlc/<issue>`. Create it with the `orca` CLI. Load the version-matched guide first (`orca skills get orca-cli`) and use the commands it lists. Do not guess subcommands.
- **Workers:** run each persona in its worktree, for example `opencode run --agent builder "<task>"`. Verify the flags with `opencode run --help` before use.
- **Verifier isolation:** run the Verifier in a separate worktree where `src/` is removed or excluded (sparse checkout). Permissions in `agents/verifier.md` are the first guard; the missing files are the strong guard. The Verifier worktree gets only `docs/adlc/`, `contracts/`, and `tests/blackbox/`.

## Rules
- Orca never changes labels or posts gate markers directly. Only the dispatcher does, via the tracker port.
- A worktree is disposable. Losing one must not lose state. Commit work to `adlc/<issue>` before the run ends.
- Workers report back by posting an `adlc:applied` result comment. Orca does not infer success from exit codes alone.
- Orca must not start a second worker for an issue while a live lease exists, even if its own process list shows none. The lease is the authority.

## Ops notes
- Log the dispatch key `K` with each Orca run so runs can be correlated with GitHub comments.
- Concurrency: at most one active worker per issue; at most 5 across the sweep.
