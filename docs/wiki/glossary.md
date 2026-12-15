# Glossary

**Summary**: Definitions of the terms the 10GOTO10 factory model uses, each linked to the page that explains it.

**Sources**: [Overview](../model/overview.md), [planning committee](../model/planning-committee.md), [closing gate](../model/closing-gate.md), [human in the loop](../model/human-in-the-loop.md), [agent fleet](../model/agent-fleet.md), [work log and attribution](../model/work-log-and-attribution.md), [continuous improvement](../model/continuous-improvement.md), [app architecture pattern](../model/app-architecture-pattern.md), [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).

**Last updated**: 2026-12-15

---

- **Baseline / advanced** — labels on parts of the model: baseline is proven in operation; advanced is specified but not yet proven. See [recipe](../recipe/README.md).
- **Closing packet** — the assembled evidence (what changed and why, gate history, verification evidence, open risks) the owner reviews at the gate. See [closing gate](../model/closing-gate.md).
- **Committee report** — the durable record of a planning session: decision, votes, rationale, plan, criteria. See [planning committee](../model/planning-committee.md).
- **Chief of staff** — see **Conductor**; the terms are synonymous.
- **Conductor** — the single front door and committee chair; not a worker seat. The conductor is the owner's chief of staff — "conductor" and "chief of staff" name the same role, and that role also chairs the planning committee. See [agent fleet](../model/agent-fleet.md).
- **Committee chair** — the role the conductor plays in planning. See [planning committee](../model/planning-committee.md).
- **Constitutional / operational tier** — the two levels of lock on standards: owner-approved versus committee-amendable. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).
- **Context brief** — the compiled wiki synthesis a seat reads at dispatch. See [continuous improvement](../model/continuous-improvement.md).
- **Control plane** — the system that runs seats in threads and worktrees with approvals and usage accounting. See [agent fleet](../model/agent-fleet.md).
- **Depth tripwire** — a limit on the needs-attention queue that slows intake instead of stretching the owner's hours. See [human in the loop](../model/human-in-the-loop.md).
- **Derived child** — an app composed from the reference implementation, recording its pattern version. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).
- **Deterministic layer** — scripted, repeatable workflows run at little or no model cost. See [agent fleet](../model/agent-fleet.md).
- **Diagnostics bundle** — traces, logs, versions, and failing-check output attached to incident-born items. See [planning committee](../model/planning-committee.md).
- **Edge** — the always-on event listener. See [agent fleet](../model/agent-fleet.md).
- **Eval suite** (advanced) — 15–25 replayed tasks that gate configuration changes. See [continuous improvement](../model/continuous-improvement.md).
- **Exception** — a recorded, scoped, expiring deviation from one standard. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).
- **Fast path / full committee path** — the two routing outcomes at intake. See [planning committee](../model/planning-committee.md).
- **Gate** — the fixed-order stations every PR passes. See [closing gate](../model/closing-gate.md).
- **Harness** — the agent runtime a seat runs in. See [agent fleet](../model/agent-fleet.md).
- **Holdout verification** (advanced) — user-journey checks stored outside the builders' reach. See [closing gate](../model/closing-gate.md).
- **Lessons file** — per-project record of failures the chair reads at planning time. See [continuous improvement](../model/continuous-improvement.md).
- **Lineage** — a model family; seats are drawn from distinct lineages. See [agent fleet](../model/agent-fleet.md).
- **Machine account** — the fleet's identity on the git host: push, never admin. See [agent fleet](../model/agent-fleet.md).
- **Needs-attention queue** — items awaiting the owner. See [human in the loop](../model/human-in-the-loop.md).
- **Owner** — the human who approves plans, reviews packets, and sets budgets. See [human in the loop](../model/human-in-the-loop.md).
- **Pattern version** — the single version line of the reference implementation and standards. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).
- **Record** — the git host as coordination surface and source of truth. See [overview](../model/overview.md).
- **Reference implementation** — the app that demonstrates every standard. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).
- **Seat** — a model × harness × effort configuration. See [agent fleet](../model/agent-fleet.md).
- **Session / sign-in / sign-out** — retired. Seats do not file work logs. See [the work record](../model/work-log-and-attribution.md).
- **Third-repetition rule** — a routine an agent performs a third time is compiled into a deterministic step. See [continuous improvement](../model/continuous-improvement.md).
- **Work item** — one issue sized for one session to clear. See [planning committee](../model/planning-committee.md).
- **Work record** — the pull request, its review verdict comments, and the queue state. Attribution is pull-request authorship and review comments. See [the work record](../model/work-log-and-attribution.md).

## Related pages

- [The wiki pattern](the-wiki-pattern.md)
- [Factory process](factory-process.md)
- [Index](index.md)
