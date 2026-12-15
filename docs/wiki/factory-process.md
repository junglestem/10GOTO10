# Factory process

**Summary**: Every change travels the same line from intake to monitor, nothing reaches production without passing the gate, and a human is in the loop at the front, the middle, and the end.

**Sources**: [The factory model overview](../model/overview.md), [the closing gate](../model/closing-gate.md).

**Last updated**: 2026-12-15

---

Every change travels the same line, and nothing reaches production without passing the gate. A failure at any station sends the work back, never forward. A human is in the loop at the front (intake), in the middle (the gate), and at the end (deploy).

```mermaid
flowchart LR
    INTAKE --> COMMITTEE --> BUILD --> GATE{{THE GATE}} --> DEPLOY --> MONITOR
    GATE -- failure at any station --> BUILD
```

## Inside the gate, in order

```mermaid
flowchart LR
    S1[Security checks] --> S2[Review bot, first pass] --> S3[Holdout verification] --> S4[Peer review] --> S5[Human review] --> S6[Review bot, final pass] --> S7[Merge]
    S1 -. failure .-> BACK[Back to build]
    S2 -. failure .-> BACK
    S3 -. failure .-> BACK
    S4 -. failure .-> BACK
    S5 -. failure .-> BACK
    S6 -. failure .-> BACK
```

## The stations

- **Intake** — the work arrives as a filed, scoped item. A human frames the problem.
- **Committee** — before code exists, independent reviewers from separate lineages argue the design and vote the approach. The output is an approved specification; nothing is built on an unapproved plan.
- **Build** — builders work the approved specification.
- **The gate** — every change passes, in order: security checks → automated review bot pass → holdout verification → peer review → human review → review-bot final pass → merge. Peer review is a full-strength station, never an optimization target. A failure at any station sends the work back to build, never forward.
- **Deploy** — only merged work deploys. A human answers for what ships.
- **Monitor** — deployed work is watched continuously, and every lesson lands back in the pattern library, so the next build starts smarter than the last.

## Related pages

- [Planning committee](planning-committee.md)
- [Closing gate](closing-gate.md)
- [Human gates](human-gates.md)
- [Continuous improvement](continuous-improvement.md)
