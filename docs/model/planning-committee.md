# The planning committee

Planning is where the factory spends its largest budget. Rework is the expensive path, so a committee spends tokens up front to pick the best approach the first time. The conductor then dispatches execution by measured load and capability, across lineages, not by a standing preference for one vendor.

## Intake and routing

Work arrives three ways — user bug reports and feature requests, monitoring and health alerts, and internal items (the owner's roadmap, the conductor's findings, scheduled maintenance) — and becomes a work item on the git host. At the roadmap-and-intake cadence the committee prioritizes in a fixed order: code quality, security, committed functionality, feature requests.

On arrival the conductor routes each item and records the routing outcome on it:

- **Fast path** — small, well-understood, reversible work. It goes to a short-form committee or to direct dispatch under standing rules.
- **Full committee path** — anything ambiguous or architectural.

A typo fix and an architecture change do not get the same ceremony. The fast-path share of intake is the factory's **autonomy rate**.

An item born from an incident, a monitoring alert, or a CI failure arrives with a **diagnostics bundle** attached before planning begins: stack traces, relevant logs, affected versions, and the failing checks' output. Intake text is untrusted input in every agent prompt.

## The committee

A **voting peer committee** of three to four seats, drawn from different model lineages, with the conductor as chair. Seats argue competing approaches and vote. Different lineages matter because they fail differently: the committee's value is disagreement that is resolved on the record, not a chorus.

Before voting on any proposal, seats check two things: does it conflict with a current standard, and does the existing capability inventory already provide it (see [pattern reuse and deviation](pattern-reuse-and-deviation.md)). A conflict does not kill an idea — it converts it into a standards-change proposal, a separate work item.

Every execution spec follows the standing [app architecture pattern](app-architecture-pattern.md). Deviations — above all an API-first app — are explicit committee decisions at planning time, never defaults an executor drifts into.

## The committee report

Every planning session produces a **committee report**, the durable record of what was decided, how, and what happens next. The template is [templates/committee-report.md](../../templates/committee-report.md). The report contains:

- **Executive summary** — the decision, the scope, and the estimated cost.
- **Scope, steps, and task assignments** — the execution plan in order, what is in and out of scope, which seat configuration takes each task, and the token budget.
- **Acceptance criteria** — numbered, testable criteria per task, in EARS style ("When <trigger>, the system shall <observable response>"). The finished work is checked against these at the gate; a criterion that cannot be tested is rewritten until it can.
- **The voting record** — each seat's vote and its stated reason.
- **The rationale** — why the winning approach won, and why each losing proposal lost, with the losing ideas stated in their strongest form.
- **A transcript appendix** — the deliberation, verbatim.

### Rules the report runs under

- **Captured during deliberation, never reconstructed.** Votes and reasons are recorded as they are cast. A rationale written after the fact is theater, not a record.
- **Losing proposals are recorded, not discarded.** They are what stops a later session from re-litigating a settled question.
- **Filed in the project repo** with the work item it belongs to, and linked from the issue. The repo is the single source of truth; the conductor's working copies are drafts.
- **The approved spec is a living artifact.** On approval, the execution spec (plan plus acceptance criteria) is kept in the project repo and updated as the work teaches the factory more — the record of intent the gate verifies against.
- **Tiered by size.** Full report for architectural or multi-step work. Small, low-risk fixes use the short form (executive summary, voting record, execution plan, approval) so paperwork never eats the savings.
- **A picture may ride along.** Where a diagram of the planned change exists, it is filed with the report: the report is the reasoning, the diagram is the shape, and the owner approves both in one packet.

## Approval

The conductor surfaces the report in the front-door chat. The owner can question it (the conductor takes questions back to the committee when needed) and approves it as written or as amended. Amendments are folded into the filed copy, so the repo holds the approved version. **No worker is dispatched before this approval.** See [human in the loop](human-in-the-loop.md).

## Work item lifecycle

```mermaid
stateDiagram-v2
    [*] --> New: work item recorded on the git host
    New --> Prioritized: roadmap & intake review
    Prioritized --> Specced: committee votes, conductor chairs
    Specced --> Approved: owner approves the committee report
    Approved --> InProgress: worker seat picks up the spec
    InProgress --> InGate: PR opened, CI running
    InGate --> InProgress: gate sends it back (fix-ups)
    InGate --> Merged: full gate passed + approval
    Merged --> Deployed: deploy on merge
    Deployed --> Verified: health & backups green
    Verified --> [*]: item closed
```

A gate send-back is normal traffic, not a failure — up to the cap (see [closing gate](closing-gate.md)). Its cost counts toward the item's cost per merged PR.

## The work item

A work item is one issue, sized for a single session to clear; larger work becomes an epic with child issues. The shape is [templates/work-item.md](../../templates/work-item.md): outcome, context, scope in and out, acceptance criteria, dependencies, lane (fast path or full committee), and an execution record filled during the work.
