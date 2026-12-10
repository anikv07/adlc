# Commands, leases, and idempotency

## Commands
Recognized only as the first line of a non-bot issue comment, case-sensitive:

| Command | Valid at gate | Effect (see dispatch R-rows) |
|---|---|---|
| `/approve` | `hitl:spec-review`, `hitl:hld-review`, `hitl:release-review` | Advance |
| `/revise <text>` | `hitl:spec-review`, `hitl:hld-review` | Revise; `<text>` is the change request |
| `/reject <reason>` | any gate | Reject or return (see dispatch) |
| `/unblock` | `hitl:blocked` | Resume from `adlc:blocked` marker |

Rules:
- Ignore comments authored by the bot account or any account type `Bot`.
- Commands inside quoted text (`>` prefix) or code fences are not commands.
- A `/revise` or `/reject` without text is rejected with a comment; no state change.

## Authorization
- `/approve` at `hitl:spec-review` and `hitl:hld-review`: user in `ADLC_APPROVERS`.
- `/approve` at `hitl:release-review`: user in `ADLC_APPROVERS` **and** repo permission `admin` or `maintain`.
- `/revise`, `/reject`, `/unblock`: user in `ADLC_APPROVERS`.
- Check with `gh api repos/{owner}/{repo}/collaborators/{user}/permission`. Unauthorized → comment "not authorized", no state change, applied marker still written so the event is not retried.

## Leases (optimistic lock)
Purpose: two runs (webhook plus sweep, or two runs of the same event) cannot both act on an issue.

1. Claim: post `<!-- adlc:lease run=<uuid> expires=<ISO-8601 UTC, now+30m> -->` as a comment.
2. Read all lease comments on the issue, ordered by comment ID. A lease is live if its `expires` is in the future and it has not been deleted.
3. The lowest-ID live lease wins. If it is not yours, delete your lease comment and exit NOOP.
4. Heartbeat: while working past 20 minutes, edit your lease comment to extend `expires`.
5. Release: delete your lease comment at the end, including on failure.

A crashed run leaves a lease that expires in 30 minutes. The next event after expiry claims it normally.

Why lowest-ID wins: all contenders post, then all read the same ordered list. Everyone reaches the same answer without a shared lock service.

## Idempotency
- Webhook deliveries carry `X-GitHub-Delivery`. Use it as the key `issue#N:dlv:<id>`.
- Command comments: key `issue#N:cmt:<comment_id>`. The same command arriving twice has the same key.
- Sweeps: key `issue#N:sweep:<UTC-hour>`. Repeating a sweep in the same hour does nothing new.
- Every side-effecting run ends with `<!-- adlc:applied key=K -->`. The dedupe check (dispatch Step 0) looks for this exact marker.
- Dedupe is checked **after** acquiring the lease and **before** acting, so a duplicate that races in still does nothing.

## Failure modes
| Failure | Behavior |
|---|---|
| API rate limit | Back off, release lease, retry on next event. Do not change labels. |
| Label write fails mid-transition | Next run posts missing gate marker first (see labels-and-state). |
| Agent run fails | Attempt counter +1 in the result comment. Breaker per AGENTS §6. |
| Two different commands in one comment | Process the first line only. Post a warning. |
