# Daily operation

The owner is fire-and-forget: you should never have to hold a follow-up in your head. Work logs, the closing gate, and standing reports are the safety net that makes that safe. See [human in the loop](../model/human-in-the-loop.md) for the model; this page is the practice.

## The single front door

Deal with the conductor, in the front-door chat. Work is dispatched to the fleet by the conductor; you do not manage seats directly. Everything agents say to each other is human-readable on the git host, so you can look underneath whenever you choose — never because you must.

## The five touchpoints

The conductor interrupts you at exactly five points. If something else interrupts you, treat it as a defect to report.

1. **A committee report is ready.** Read it ([how](reviewing-a-committee-report.md)) and approve as written, approve as amended, or reject. Nothing is dispatched until you do.
2. **A spike needs approval.** Exploratory work that is not yet an approved plan asks first. Decide whether the question is worth the spend.
3. **A judgment call.** Scope, money, direction. The conductor brings options already worked out; pick one or redirect.
4. **A merge is ready, with its order.** Review the [closing packet](reviewing-a-closing-packet.md) and merge in the order given.
5. **You are holding up the work.** Anything waiting on you is flagged plainly as your bottleneck, including in the daily status report. Clear these first.

## The merge queue

The conductor owns the queue. A pull request is not clear until the conductor says "merge now", and the call carries its place in the order. The order exists to avoid rework: PRs that touch the same ground merge in the sequence that conflicts least, and parallel work on the same files is serialized or deliberately stacked. **Merge from the queue, never from the raw PR list.**

## What you do not hear

Rebases, fix rounds, review rounds, thread completions. Silence means everyone is working. If you are waiting on something and see nothing, ask — a missing message is never a dropped thread; the work logs and the conductor's watch hold the state.

## Standing reports

- **Daily factory status** — open items, current priority, capacity, and the list of items awaiting you.
- **Factory pulse** — a small summary every couple of hours while the factory is active: merges, work in flight, anything waiting on you. Silent when nothing changed, and silent when the factory is idle.

Set the times that suit you. Do not add reports that say nothing.

## The attention budget

Your review time is budgeted like token spend. Decide how many hours a week you will give the factory, and set a **depth tripwire** on the needs-attention queue: if the number of items awaiting you (reports, packets, escalations) exceeds the set depth, intake slows — fast-path routing tightens and new committee work pauses — instead of your hours stretching to meet the queue. If the tripwire trips often, either the depth is too low or review is the bottleneck; see [troubleshooting](troubleshooting.md).

A step that routinely needs you to re-join, re-approve, or re-authenticate is a design defect. Report it rather than absorbing it.

## Things that never run unattended

Dispatching committee-planned work before you approve its report; destructive or irreversible production data operations; credential or access changes. Expect to be asked, in the front-door chat, every time.

## Reading a work-log session

Each session is one file in `docs/worklog/` in the project repo, one per agent session. To read one:

1. **Header** — seat configuration, work item, timestamps. Confirm the seat matches what the committee report assigned.
2. **Sign-in** — the assignment as given, with scope boundaries. Does it match the approved spec?
3. **Progress updates** — status (on track, at risk, blocked), what was done, the next step, and an ETA with its basis and as-of time. A stale as-of time means a stale ETA. A blocked entry names the blocker.
4. **Sign-out** — outcome (PR opened, handed back, escalated), blockers, human touches, conformance to the standards or the exception relied on, one-line summary.
5. **Closing note by the conductor** — appears only if the thread died; it says so.

Logs are append-only. A correction is a new entry, not an edit. Cost is not in the log: it comes from the usage ledgers and is joined to the PR by the `Session:` ID.

Use the logs as a sensor: stations that generate many send-backs, blown ETAs, or rework rounds show up there. Ask the conductor to query it rather than guessing.

## Tempo posture

Decide, once, how the factory runs: around the clock with workers at full access inside isolated workspaces and the closing gate as the stopping point, or in scheduled windows with more supervision. Either way, human gates wait for you without blocking unrelated work. Be honest with yourself about how often you can show up; the posture should match.

## Cadences

- **Roadmap and intake review** — what gets worked, in what order: quality, security, and committed functionality before feature requests. Also where expired exceptions and standards drift are decided.
- **PR / release review** — merges approved from the queue, and production upgrades.
- **Nightly sweep** — runs without you; you merge the one wiki PR it may open.
