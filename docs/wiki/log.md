# Wiki log

Append-only record of wiki operations. Each entry carries the date, the source, and what changed. Corrections are new entries, never edits.

## 2026-12-15 — Factory scheduling

- **Source**: owner direction on scheduling and the work record.
- **Pages updated**: [conductor and seats](conductor-and-seats.md), [continuous improvement](continuous-improvement.md), and [index](index.md). The [fleet model](../model/agent-fleet.md#scheduling) defines the scheduling rules. The recipe applies them at dispatch and at the gate and uses the work record for operational evidence.

## 2026-12-15 — Docs currency

- **Source**: owner rulings on the work record, the closing gate, dispatch, and stacked merges. No new raw source.
- **Pages updated**: [work record](work-log.md) (seats do not file work logs; the pull request, review verdict comments, and queue state are the record), [closing gate](closing-gate.md) (peer review at full strength; review bot is a role), [factory process](factory-process.md) (station names aligned to the gate), [planning committee](planning-committee.md) and [conductor and seats](conductor-and-seats.md) (dispatch by measured load and capability across lineages), [glossary](glossary.md), [index](index.md).
- **Flagged, not rewritten**: [continuous improvement](../model/continuous-improvement.md) (work log as sensor, eval corpus, inbox notes at sign-out) and its wiki compilation; [pattern reuse](../model/pattern-reuse-and-deviation.md) (conformance attested at work-log sign-out); [agent fleet](../model/agent-fleet.md) (seat scoring and the container-tier trigger still cite the work log) and the same scoring sentence on [conductor and seats](conductor-and-seats.md); [overview](../model/overview.md) feedback row and the cost-per-merged-PR metric, which still sum sessions. The ruling does not name replacements for those.

## 2026-12-11 — Seed ingest

- **Source ingested**: the model pages in [../model/](../model/) (overview, planning committee, closing gate, human in the loop, agent fleet, work log and attribution, continuous improvement, app architecture pattern, pattern reuse and deviation) and the factory process diagram draft.
- **Pages created**: [index](index.md), [factory process](factory-process.md), [planning committee](planning-committee.md), [closing gate](closing-gate.md), [conductor and seats](conductor-and-seats.md), [work log](work-log.md), [the wiki pattern](the-wiki-pattern.md), [app architecture pattern](app-architecture-pattern.md), [pattern reuse](pattern-reuse.md), [human gates](human-gates.md), [continuous improvement](continuous-improvement.md), [glossary](glossary.md).
- **Flagged**: nothing ambiguous, except that a design-rationale page is deliberately not part of the seed.

## 2026-12-26 — Canonical artifacts and dispatch

- Indexed the [canonical artifact layout and dispatch rules](../model/overview.md#canonical-artifacts-and-dispatch).
- Updated the [work record page](work-log.md) after removing the retired session template.

## 2026-12-28 — Design plumb line

- Indexed the [design plumb line](../model/pattern-reuse-and-deviation.md#design-plumb-line) and linked it from the [app-pattern recipe](../recipe/10-the-app-pattern.md).
