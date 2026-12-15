# The factory bootstrap

A numbered recipe for standing up a working software factory from nothing. You follow it in order, and each stage ends with a **Done when** check you must pass before starting the next.

When you finish you have:

- a record (a git host with a rule-bound `main`) and a machine account the fleet works as;
- an always-on fleet host and a control plane running seats from distinct model lineages;
- a planning committee, a conductor, an edge, and a deterministic layer;
- a compiled wiki in every repo, a work record (the pull request, its review verdict comments, and the queue state — no seat files a work log), and a closing gate;
- one app scaffolded on the [app architecture pattern](../model/app-architecture-pattern.md); and
- one real change taken from a work item to production through all of it.

This recipe is the **factory bootstrap**: it builds the machinery that builds software. It is not a guide to deploying an application, and it does not tell you where to host your apps. Stage 10 scaffolds an app only to prove the pattern's checks work.

For the concepts behind each stage, read the [model](../model/overview.md). For running the factory once it exists, see the [guide](../guide/README.md).

## The sequence

| Stage | Page | What you build | Label |
|---|---|---|---|
| 0 | [Before you begin](00-before-you-begin.md) | The decisions, and a one-page charter | Baseline |
| 1 | [The record](01-the-record.md) | The git host, a machine account, secret scanning, a `main` ruleset | Baseline |
| 2 | [The host](02-the-host.md) | An always-on, private-network-only fleet host with tested backups | Baseline |
| 3 | [The control plane](03-the-control-plane.md) | The control plane and a verified seat connection per lineage | Baseline (per-task containers: advanced) |
| 4 | [The seats and the committee](04-the-seats-and-the-committee.md) | Seat configurations, the committee prompt, the report template | Baseline |
| 5 | [The conductor](05-the-conductor.md) | The single front door and its rules | Baseline |
| 6 | [The edge and the deterministic layer](06-the-edge-and-the-deterministic-layer.md) | An event listener and scripted workflows | Baseline |
| 7 | [The knowledge layer](07-the-knowledge-layer.md) | The compiled wiki in every repo | Baseline |
| 8 | [The work record](08-the-work-record.md) | Pull request, review verdict comments, and queue state as the record | Baseline |
| 9 | [The closing gate](09-the-closing-gate.md) | CI, security station, review bot, peer review, human packet | Baseline (holdout verification: advanced) |
| 10 | [The app pattern](10-the-app-pattern.md) | One app on the modular-monolith pattern with enforcing checks | Baseline |
| 11 | [The first end-to-end run](11-the-first-end-to-end-run.md) | One small real item, intake to production | Baseline |
| 12 | [Run it](12-run-it.md) | Cadences, the attention budget, the improvement loop | Baseline (eval suite, container tier: advanced) |

## How to use it

1. Read stage 0 completely before touching anything. Its decisions shape every later stage, and several are expensive to reverse.
2. Do the stages in order. Later stages assume the earlier ones exist and pass their checks.
3. Do not skip a **Done when** check. Each is a small, observable test, written so that a failure shows up immediately and not three stages later.
4. Use the [templates](../../templates/) as starting points and edit them to fit. Keep what you adopt in your own repos; this repo is a source, not a dependency.
5. Commit the decisions you make along the way (the charter, seat definitions, gate definition) to your own record, so the factory can read them.

## Baseline and advanced — an honest note

Every stage and sub-part is labelled:

- **Baseline** — proven in operation. It has been run in a real factory, with a real owner, through real work, and it held.
- **Advanced** — specified, not yet proven. The design is written down and the reasoning is sound, but it has not been exercised enough to call settled.

Three things are advanced:

1. **Holdout verification** at the gate: browser-driven scenarios stored outside the builders' edit reach.
2. **The eval suite**: replayed tasks that measure whether a configuration change helps or hurts.
3. **Per-task container isolation** for worker seats, as a tier above isolated worktrees.

Build the baseline first. Add an advanced part when your own record shows you need it, and treat the first run as an experiment. Where this recipe describes an advanced part, it says so.

Next: [Stage 0 — Before you begin](00-before-you-begin.md)
