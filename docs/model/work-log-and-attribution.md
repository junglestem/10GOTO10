# Work log and attribution

How the factory knows who did what: work is **assigned to a named seat on the front end**, outcomes are **credited from PRs on the back end**, and a per-session work log joins the two. The oversight board's bench, contributions, and cost views are all read off this log — it is their intake shape.

Token and cost figures do **not** come from the log. They come from an aggregator that reads each harness's own session ledger and joins sessions to PRs mechanically. The log carries only what ledgers cannot know: attribution, outcomes, blockers, rework, and human touches. Self-reported cost is not used.

## The session

A **session** is one agent, on one work item, in one execution seat — a control-plane thread for committee and conductor work, an isolated worktree thread for worker execution. It opens when the agent signs in on dispatch and closes when it signs out at handoff.

- **Session ID:** `<YYYY-MM-DD>-<repo>-<issue>-<seat>`, for example `2027-03-14-orders-service-12-seat-a-high`. Date-first so files sort by day.
- **One file per session:** `docs/worklog/<session-id>.md` in the project repo. Per-session files mean no two writers ever touch the same file — no merge conflicts, ever.
- **Format:** a small structured header (seat, thread, work item, timestamps) over plain-markdown entries — machine-readable for the board, human-readable for the owner, like everything else in the factory. The template is [templates/work-log-session.md](../../templates/work-log-session.md).

## Sign-in — on accepting dispatch

Written by the agent; the conductor verifies it exists before considering the session dispatched. The shepherding rule: work isn't started until the record is.

- Timestamp, host and thread, seat configuration (lineage × harness × effort)
- Work item (issue link) and its committee report
- The assignment, as given — the task and its scope boundaries

## Progress updates — appended during the session

Required at the first meaningful milestone, at any material change to the ETA, on becoming blocked or unblocked, and at least once per working day on long tasks.

- Timestamp, status (on track · at risk · blocked)
- Done since the last update; next step
- **ETA:** an estimate, with its basis ("two test files left to port") and its as-of time. An ETA is never a commitment, and the board shows its age — a stale ETA reads as stale.
- A blocked update names the blocker. These feed the needs-attention queue and cross-check the conductor's blocked-thread watch.

## Sign-out — at handoff

- Timestamp, outcome: PR opened (link) · handed back · escalated
- Blockers encountered and human touches (the owner's interventions)
- Conformance: that the work followed the applicable standards, or names the exception relied on (see [pattern reuse and deviation](pattern-reuse-and-deviation.md))
- One-line summary of what changed

Cost is deliberately **not** a sign-out field.

Sign-out is part of clearing the gate: a thread's work is not Cleared until its session is signed out. If a thread dies mid-session, the conductor closes the session with a note saying exactly that — the record stays honest about how it ended.

## Back-end attribution

- Every PR body carries `Session: <session-id>`; the issue link comes from the git host's own closing keywords.
- **Contributions** credit the seat configuration that ran the session: commits, PRs opened / merged / reviewed, by project and factory-wide.
- **Cost per merged PR** sums the aggregator's per-session costs across *every* session that touched the item — including gate send-back rework sessions. The aggregator joins sessions to PRs mechanically via the `Session:` ID. Rework is not free and does not hide.
- A PR from the fleet with no session behind it is unattributed work: a process exception, surfaced on the oversight board, not silently absorbed.

## The work log as eval corpus

The log is also the raw material for the factory's **eval suite** *(advanced — specified, not yet proven)*: 15–25 replayed tasks drawn from real merged PRs — including rework and failure cases, not just clean runs — each with its recorded outcome as the expected result. The suite runs whenever a seat configuration, committee prompt, or reviewer config changes, so a configuration change is measured against the factory's own history before it is trusted with live work. Sessions are the natural unit: a replay re-runs the session's assignment and compares the outcome — gate result, send-backs, cost — against what the log recorded. See [continuous improvement](continuous-improvement.md).

## Rules

- **Append-only.** Corrections are new entries, never edits. The log is an audit trail, not a draft.
- **Sessions run whenever dispatched work runs.**
- **Minimal by default.** A session's log carries the session, its lineage, its cost, its outcome, and one line of substance. The detail lives in the pull request and the record; the log is the index that points to it.
- **One writer per file, always the session's own agent.** The conductor writes only the closing note for a dead thread, marked as the conductor's.
