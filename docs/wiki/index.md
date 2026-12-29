# Wiki index

The catalog of this wiki, read first. Each page compiles one or more documents in [../model/](../model/) and cites them. Based on Andrej Karpathy's LLM wiki pattern; operating rules are in [../schema/wiki-schema.md](../schema/wiki-schema.md).

## The factory

- [Factory process](factory-process.md) — the line from intake to monitor, the gate's stations in order, and where humans sit.
- [Planning committee](planning-committee.md) — the voting peer committee, routing, and the committee report.
- [Closing gate](closing-gate.md) — the ordered stations every PR passes, loop caps, and risk-tiered merging.
- [Conductor and seats](conductor-and-seats.md) — the fleet's roles, seat configurations, scheduling, and trust boundaries.
- [Human gates](human-gates.md) — the five touchpoints, what never runs unattended, and the attention budget.
- [Work record](work-log.md) — the pull request, review verdict comments, and queue state; seats do not file work logs.
- [Continuous improvement](continuous-improvement.md) — sensors, lessons, the eval suite, and the third-repetition rule.

## Patterns

- [Canonical artifacts and dispatch](../model/overview.md#canonical-artifacts-and-dispatch) — where shared artifacts live, how briefs reference them, and the app verification skill exception.

- [App architecture pattern](app-architecture-pattern.md) — modular monolith, HTMX-first, service seam, API per consumer.
- [Pattern reuse](pattern-reuse.md) — reference implementation, derived children, standards, exceptions, and the [design plumb line](../model/pattern-reuse-and-deviation.md#design-plumb-line).
- [The wiki pattern](the-wiki-pattern.md) — raw, wiki, inbox, schema, and how ingest, Q&A, and lint work.

## Reference

- [Glossary](glossary.md) — the model's terms, each linked to its page.
- [Log](log.md) — append-only record of wiki operations.

## Other collections

- [Model](../model/overview.md) — the canonical model pages these pages compile.
- [Recipe](../recipe/README.md) — the factory bootstrap, stage by stage (`00-before-you-begin.md` through `12-run-it.md`).
- [Guide](../guide/README.md) — how the owner runs the factory day to day.
- [Schema](../schema/README.md) — the folder standard and wiki rules.
