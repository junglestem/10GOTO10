# Stage 8 — The work record

**Label: baseline** (proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

The mechanism that records who did what: every dispatched piece of work opens a work-log session, every PR names its session, and cost comes only from the harnesses' own ledgers. The model is in [work log and attribution](../model/work-log-and-attribution.md); this stage makes it real.

## Steps

1. **Adopt the session ID format.** `<YYYY-MM-DD>-<repo>-<issue>-<seat>`, date first so files sort by day.
2. **Add the template.** Put [../../templates/work-log-session.md](../../templates/work-log-session.md) where seats can copy it, and create `docs/worklog/` in each project repo. One file per session, named for its session ID, so no two writers ever touch the same file.
3. **Teach the three entries.** Sign-in on accepting dispatch (timestamp, host and thread, seat configuration, work item and report, the assignment as given); progress updates (status, done, next, ETA with its basis and as-of time; a blocked update names the blocker); sign-out at handoff (outcome, blockers, human touches, conformance, one-line summary).
4. **Make the conductor verify sign-in.** Work is not considered dispatched, and not started, until the session record exists. Put this in the conductor's rules.
5. **Require `Session: <session-id>` in every PR body.** Add it to the pull-request template and check for it as part of the gate (a simple scripted check on the PR body is enough). A PR from the fleet with no session behind it is a process exception, not something to absorb silently.
6. **Set up the cost ledger.** Cost data comes only from an aggregator that reads each harness's own session ledger on each host and joins sessions to PRs mechanically through the `Session:` ID. Do not ask seats to self-report tokens or cost. For each seat, verify that its harness actually records usage; if one does not, mark its cost as unknown rather than estimating.
7. **Close dead sessions honestly.** If a thread dies mid-session, the conductor closes the session with a note saying exactly that, marked as the conductor's. The conductor writes nothing else in another seat's file.

## Decisions

- Which fields your oversight board reads from the log (bench, contributions, cost views).
- How often long tasks must post a progress update (the model's default: at least once per working day).

## Pitfalls

- Editing earlier entries. The log is append-only; corrections are new entries.
- Putting cost in the sign-out. It is deliberately absent.
- Sessions that span several work items. A session is one agent, one work item, one seat.
- Forgetting rework. Cost per merged PR sums every session that touched the item, send-back rounds included.

**Done when** a PR carries `Session: <id>` in its body and the log file with that ID exists, is signed in, and resolves to the PR; and the ledger aggregator reports a cost for that session without anyone typing a number.

Next: [Stage 9 — The closing gate](09-the-closing-gate.md).
