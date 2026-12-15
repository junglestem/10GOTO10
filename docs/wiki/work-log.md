# Work record

**Summary**: Seats do not file work logs. The pull request, its review verdict comments, and the queue state are the record; attribution is pull-request authorship and review comments.

**Sources**: [The work record and attribution](../model/work-log-and-attribution.md).

**Last updated**: 2026-12-15

---

## Stopped

Seats do not file work logs, by owner ruling on 2026-12-13. There is no sign-in file, no `docs/worklog/` session, and no `Session:` line a pull request must carry. The old session template is a retired notice, not a form.

## The record

- **The pull request** — authorship is the seat that did the work.
- **Review verdict comments** — a reviewer comments and names the head it reviewed. A reviewer never pushes commits to that branch: a push moves the head and invalidates the verdict.
- **The queue state** — the conductor's merge queue holds readiness and order.

Token and cost figures are not part of this record and are never self-reported. Where the factory keeps them, they come from each harness's own ledger.

## Attribution

Contributions credit the authoring seat and the seat that wrote each review comment. A pull request whose authorship does not show which seat did the work is a process exception, surfaced on the oversight board.

## Related pages

- [Conductor and seats](conductor-and-seats.md)
- [Continuous improvement](continuous-improvement.md)
- [Closing gate](closing-gate.md)
- [Glossary](glossary.md)
