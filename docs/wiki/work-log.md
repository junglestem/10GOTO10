# Work log

**Summary**: Each dispatched session writes one append-only file — sign-in, progress, sign-out — whose session ID rides in the PR body, joining front-end assignment to back-end attribution.

**Sources**: [Work log and attribution](../model/work-log-and-attribution.md).

**Last updated**: 2026-12-11

---

## The session

A session is one agent, on one work item, in one seat. The ID is `<YYYY-MM-DD>-<repo>-<issue>-<seat>`; the file is `docs/worklog/<session-id>.md`. One writer per file means no merge conflicts. Work is not started until the sign-in record exists. The template is [work-log-session.md](../../templates/work-log-session.md).

## What the log carries

Attribution, outcomes, blockers, rework, and human touches. ETAs carry their basis and as-of time. Cost is deliberately absent: an aggregator reads each harness's session ledger and joins sessions to PRs via the `Session:` line in the PR body. Self-reported cost is not used.

## Attribution and cost

Contributions credit the seat configuration that ran the session. Cost per merged PR sums every session that touched the item, rework included. A fleet PR with no session behind it is a process exception.

## Corpus for the eval suite

The log is the raw material for the eval suite (advanced — not yet proven): 15–25 replayed tasks from real merged PRs, including failures, run when a seat configuration, committee prompt, or reviewer configuration changes.

## Rules

Append-only; corrections are new entries. A dead thread's session is closed by the conductor with a note saying so.

## Related pages

- [Conductor and seats](conductor-and-seats.md)
- [Continuous improvement](continuous-improvement.md)
- [Closing gate](closing-gate.md)
- [Glossary](glossary.md)
