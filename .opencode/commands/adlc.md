---
description: "ADLC entry point. Usage: /adlc dispatch <issue#> | /adlc dispatch --sweep | /adlc status <issue#>"
agent: operator
---

Run the ADLC command: $ARGUMENTS

Parse the first word as the subcommand.

- `dispatch <issue#>`: run one dispatch cycle for that issue exactly as specified in `.opencode/playbooks/dispatch.md` (Steps 0 to 4), using the GitHub/Orca adapter in `.opencode/adapters/github-orca/`. Report the decision row (R#), the key K, and any result comment posted.
- `dispatch --sweep`: list open issues with a `phase:*` label and run dispatch for each, at most 5 at a time. Report a one-line summary per issue.
- `status <issue#>`: read labels and gate marker only. Report track, phase, gate, and the traceability counts (verified / total AC) if `docs/adlc/` exists. Make no changes.

If the subcommand is missing or unknown, print the usage line above and stop.
