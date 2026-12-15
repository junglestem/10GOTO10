# Stage 12 — Run it

**Label: baseline**, except the **eval suite** and **per-task container isolation**, which are **ADVANCED** (specified, not yet proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

A factory that runs day to day without consuming the owner. The daily practice is in the [guide](../guide/README.md); the model behind it is in [human in the loop](../model/human-in-the-loop.md) and [continuous improvement](../model/continuous-improvement.md).

## Standing cadences and reports

1. **Roadmap and intake review** — what gets worked, in what order: quality, security, committed functionality, then feature requests.
2. **PR / release review** — merges from the queue, production upgrades.
3. **Daily factory status** — open items, current priority, capacity, and the bottleneck list of items awaiting the owner.
4. **Factory pulse** — a small summary every couple of hours while the factory is active; silent when nothing changed.
5. **Cost reporting** — aggregated from harness ledgers on a cadence you choose.
6. **Deploy watch** — the platform's services and latest deploys compared against the record on a short cadence; failed or missed deploys get a bounded response, code causes become filed work items, dashboard-only actions escalate to the owner. See [CI/CD](../guide/cicd.md).
7. **Nightly documentation sweep** — the day's merged work checked against the docs and the wiki.

Set times and frequencies yourself; the model fixes the shape, not the clock.

## The attention budget

Decide the owner's weekly hours for the factory and the depth of the needs-attention queue at which a **tripwire** fires. When the queue exceeds that depth, intake slows and fast-path routing tightens; the owner's hours do not expand to meet the queue. Track human touches per PR as a metric. A step that routinely needs the owner to re-join, re-approve, or re-authenticate is a design defect: fix the step.

## The improvement loop

- **The work record is the sensor.** Read PR history, review verdicts, and queue state for send-backs, blockers, and rework. Look for the station where they recur.
- **Lessons.** Incidents and post-deploy failures auto-file labelled work items with a diagnostics bundle and append to the lessons file; the committee chair reads it at planning time.
- **The third-repetition rule.** When an agent performs the same routine a third time, compile it into a deterministic scripted step and track the deterministic share.
- **The nightly sweep.** Undocumented material changes are written into the wiki the same night (one PR, the owner merges); gaps in a repo's own docs become docs issues in that repo.
- **The pressure test.** Re-run a stress test of the design periodically and whenever the field moves.

## When to add the eval suite (ADVANCED)

Add it once you have a few dozen merged PRs with recorded outcomes, including rework. Build 15–25 replayed tasks from real merged PRs, each with its recorded outcome as expected result, and run it whenever a seat configuration, committee prompt, or reviewer config changes. It is specified but not yet proven; treat the first runs as calibration of the suite itself. Its measurements are also what justify enabling risk-tiered merging: set the criteria thresholds from the track record, never from feel.

## When to add the isolation tier (ADVANCED)

Worktree isolation (fresh workspace, task-scoped credentials, provider keys outside the workspace, no production credentials reachable) is the baseline. Per-task containers, or a lighter sandbox on the same host, are specified but not yet proven. Add one only when the [work record](../model/work-log-and-attribution.md) shows the baseline boundary is not enough, and evaluate the lighter tier first. See [agent fleet](../model/agent-fleet.md).

## Pitfalls

- Reporting cost without outcome counters.
- Enabling risk-tiered merging before there is data.
- Growing the owner's hours instead of slowing intake.
- Never re-running the pressure test.

**Done when** the standing reports arrive on schedule, the tripwire depth and weekly hours are written down, the lessons file and nightly sweep are running, and the next candidates for the eval suite and the isolation tier are noted with the evidence that would trigger each.

Back to the [recipe README](README.md).
