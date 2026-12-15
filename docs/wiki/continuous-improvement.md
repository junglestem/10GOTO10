# Continuous improvement

**Summary**: The factory finds and designs out its own weak stations: the work record is the sensor, lessons change the process, and repeated routines are compiled into deterministic steps.

**Sources**: [Continuous improvement](../model/continuous-improvement.md), [work log and attribution](../model/work-log-and-attribution.md).

**Last updated**: 2026-12-11

---

## Mechanisms

- **Work record as sensor** — pull request history, review verdicts, and queue state show send-backs, blockers, and rework.
- **Outcome counters** — cost per merged PR is always read beside change-failure rate, escaped defects, and human touches.
- **Incidents feed planning** — failures file labelled work items and append to the lessons file the chair reads at planning time.
- **Eval suite** (advanced — not yet proven) — replayed tasks gate configuration changes.
- **Drift check** — documentation compared with the live ruleset, CI, and bot configuration.
- **Third-repetition rule** — a routine an agent performs a third time is compiled into a deterministic step; the deterministic share should climb.
- **Wiki and nightly sweep** — notes ingested, merged work swept for documentation gaps, structure checked.
- **Pressure test** — the design is re-stress-tested on a cadence.

## Related pages

- [Work record](work-log.md)
- [The wiki pattern](the-wiki-pattern.md)
- [Closing gate](closing-gate.md)
- [Glossary](glossary.md)
