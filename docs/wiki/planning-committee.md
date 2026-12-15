# Planning committee

**Summary**: Planning is a voting peer committee of three to four seats from different model lineages, chaired by the conductor, whose output is a committee report the owner approves before anything is built.

**Sources**: [The planning committee](../model/planning-committee.md), [the factory model overview](../model/overview.md).

**Last updated**: 2026-12-15

---

## Why a committee

Rework is the expensive path, so the factory spends its larger budget at planning to pick the best approach the first time. Different lineages fail differently; the value is disagreement resolved on the record. The conductor then dispatches execution by measured load and capability, across lineages, not by a standing preference for one vendor.

## Routing

Every work item is routed on arrival and the outcome is recorded on the item:

- **Fast path** — small, well-understood, reversible. Short-form committee or direct dispatch under standing rules.
- **Full committee path** — ambiguous or architectural.

The fast-path share of intake is the autonomy rate. Items born from incidents carry a diagnostics bundle before planning starts.

## The report

The committee report holds the executive summary, scope and assignments, numbered EARS-style acceptance criteria, the voting record, the rationale (losing proposals in their strongest form), and a transcript appendix. Votes are captured during deliberation, never reconstructed. The approved spec is filed in the project repo as a living artifact. The template is [committee-report.md](../../templates/committee-report.md).

## Checks before a vote

Seats check every proposal against current standards and the capability inventory. A conflict converts the idea into a standards-change proposal rather than killing it (see [pattern reuse](pattern-reuse.md)). Every spec follows the [app architecture pattern](app-architecture-pattern.md); deviations are explicit committee decisions.

## Approval

The owner approves as written or as amended; amendments are folded into the filed copy. No worker is dispatched before approval (see [human gates](human-gates.md)).

## Related pages

- [Conductor and seats](conductor-and-seats.md)
- [Closing gate](closing-gate.md)
- [Human gates](human-gates.md)
- [Factory process](factory-process.md)
- [Glossary](glossary.md)
