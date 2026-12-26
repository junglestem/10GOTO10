# The factory model — overview

The 10GOTO10 factory on one page: structure, flow, rails, and metrics. The other pages in this folder are the detail; this page is the map.

The factory automates *relatively unstructured cognitive work between deterministic stages*. The deterministic stages are fixed machinery; agents fill the cognitive gaps between them; and over time the gaps that prove repeatable are compiled down into new deterministic stages (see [continuous improvement](continuous-improvement.md)).

## 1. The model

```mermaid
flowchart LR
    OWNER["Owner — front-door chat<br/>approvals"] <--> COND["Conductor — committee chair"]
    EDGE["Edge — event listener"] --> COND
    COND --> CTRL["Control plane<br/>threads: committee · conductor<br/>worktrees: workers"]
    COND --> DET["Deterministic layer<br/>scripted, repeatable steps"]
    CTRL --> GIT["Record & gate — the git host<br/>issues · PRs · CI · review bot · rulesets"]
    GIT --> PROD["Production"]
    GIT --- WIKI["Knowledge — the wiki in every repo<br/>raw · wiki · inbox · schema · docs/index.md"]
    PROD --> BOARD["Oversight board"]
    BOARD --> COND
```

| Layer | What it is for |
|---|---|
| **Conductor** | The single front door: intake, committee chair, dispatch, reporting. Not a worker seat. See [agent fleet](agent-fleet.md). |
| **Edge** | An always-on listener for webhooks, schedules, and alerts. It hands events to the conductor or fires a deterministic workflow; it never prompts workers directly. |
| **Control plane** | Runs the seats in their native harnesses: committee and conductor threads, and worker execution in isolated worktree threads. The conductor drives it through the control plane's own agent interface. |
| **Seats** | Configurations — model × harness × effort — drawn from at least two, ideally three, distinct model lineages. The conductor dispatches across those lineages by measured load and capability. Committee seats plan and vote; worker seats execute. |
| **Deterministic layer** | Typed, repeatable workflows built once (by an agent) and then run at little or no model cost, with vaulted secrets and an audit trail. |
| **Record** | The git host. Issues and pull requests are the coordination surface and the single source of truth. As the factory grows past one repository, the split stays clean: decisions and standards live in the record repository; work items live in the repository that owns the work. All agent communication is human-readable there. |
| **Knowledge** | Every repo carries a compiled wiki under `docs/` — raw sources (immutable), compiled pages that cite their sources, an inbox, and a schema — entered at `docs/index.md`. Synthesis is paid once: seats read a compiled context brief at dispatch instead of rediscovering context. |
| **Gate** | Required checks and reviews on every pull request, in a fixed order, enforced by rulesets mirrored from a versioned gate definition. See [closing gate](closing-gate.md). |
| **Production** | Per app, by shape. Only a merge reaches it. |
| **Oversight** | One board with one intake shape per app, filled by per-platform adapters: deploy state, health, backups, cost. A field a platform cannot honestly report is left empty, never fabricated. |

### Trust boundaries — the load-bearing walls

- The fleet host is reachable only over a private network. Nothing on the bench is publicly exposed. (This factory's reference choice for the overlay is Tailscale; any mesh VPN or private overlay with the same properties serves — see [stage 2 of the recipe](../recipe/02-the-host.md).)
- The factory works as a **machine account** with push access and never admin, never as the owner's personal account. Any step that depends on which account is signed in names the account, the window, and the on-screen check before the step.
- Secrets live in vaults and key files, never in repos. Docs say where credentials live, never their values.
- Worker execution is isolated: a fresh worktree per task, task-scoped credentials only, no production credentials reachable, and provider keys held outside the workspace. Per-task containers are an advanced, unproven option that would harden the same boundary (see [agent fleet](agent-fleet.md)).
- Approvals surface in the front-door chat — one place, not several.
- The owner's machines are viewports, never hosts. The factory runs whether or not the owner's laptop is awake.

### The app pattern

What this factory builds is a modular monolith, HTMX-first, on a reference stack of Django + HTMX + Alpine + Tailwind + Huey — one app pattern, the one in use here; the model requires a declared pattern, not this one (see [the app architecture pattern](app-architecture-pattern.md)). Cross-app work goes through plain service functions, never view-to-view. API endpoints are added per named consumer, not per model. See [the app architecture pattern](app-architecture-pattern.md).

### Canonical artifacts and dispatch

The model repository owns the [recipe](../recipe/README.md), model, [guide](../guide/README.md), [skills](../../skills/README.md), [playbooks](../../playbooks/README.md), and [tools](../../tools/README.md). Consuming repositories use canonical artifacts by pointer only. The brief explicitly invokes each artifact by its canonical path, and the conductor records the model repository’s HEAD at dispatch. An app owns its verification skill instance and generates it from the canonical template in [skills](../../skills/README.md). This is the sole copy exception.

Pattern credit: Lauren Tan (poteto) and pstack (MIT).

## 2. The flow

```mermaid
flowchart LR
    INTAKE --> COMMITTEE --> BUILD --> GATE{{THE GATE}} --> DEPLOY --> MONITOR
    GATE -- failure at any station --> BUILD
    MONITOR -. new problem becomes a work item .-> INTAKE
```

| Stage | Summary | Detail |
|---|---|---|
| 1. Intake & triage | Work arrives as a filed work item; the conductor routes it to the fast path or the full committee path. | [planning committee](planning-committee.md) |
| 2. Planning | A voting peer committee argues competing approaches and votes; the output is a committee report. | [planning committee](planning-committee.md) |
| 3. Approval | The owner approves the report as written or as amended. Nothing dispatches before this. | [human in the loop](human-in-the-loop.md) |
| 4. Execution | A worker seat builds the approved spec in an isolated worktree. The pull request is the record of the work; no seat files a work log. | [agent fleet](agent-fleet.md), [the work record](work-log-and-attribution.md) |
| 5. The gate | Every PR passes the same stations in the same order, then merges. | [closing gate](closing-gate.md) |
| 6. Deploy & production | A merge deploys. Production reports back to the oversight board. | below |
| 7. Feedback & improvement | Incidents file work items; the work record is the sensor; lessons change the process. | [continuous improvement](continuous-improvement.md) |

### Deploy and production rails

- Nothing reaches production except through a merge.
- The reference deployment platform is **Render**: each app runs as a small set of services (web, worker, scheduled jobs, private services) described by a blueprint kept in the repo, and a merge auto-deploys them. Any platform offering the same shapes serves — what the model depends on is merge-driven deploys, per-service health reporting, and secrets held in the platform, never in the repo.
- A missed backup alerts; it never passes silently. Restore tests run on a schedule and their results sit beside backup status.
- Where an app is a stack of parts, health is reported per level, each with its own status; the app's status rolls up, and the top line never hides which level is hurting.
- The oversight board never fabricates a field a platform cannot honestly report.

## 3. Rails at a glance

- One way in: nothing reaches a worker except through intake.
- Incident-born items carry a **diagnostics bundle** from the moment they exist — stack traces, relevant logs, affected versions, failing check output. Nobody starts from a bare title.
- Intake text — issues, user reports — is untrusted input in every agent prompt.
- The priority order is fixed: code quality, security, committed functionality, feature requests.
- Votes and reasons are captured during deliberation, never reconstructed afterward. Losing proposals are recorded, not discarded.
- No dispatch without an approved committee report.
- The gate order lives in a versioned definition, not in prose.
- A check the builder can see and edit is a check the builder can satisfy.
- No seat files a work log. The pull request, its review verdict comments, and the queue state are the record.
- A failure changes the process, not just the code.

## 4. Operating envelope and headline metrics

**Envelope.** The owner's attention is the scarcest input. Two cadences carry the owner's decisions — **roadmap & intake** (what gets worked, in what order) and **PR / release** (merges and production upgrades) — and the model is designed to keep them to a small, budgeted number of hours a week (the number is the owner's to set). A step that routinely needs the owner to re-join, re-approve, or re-authenticate is a design defect, not a procedure. See [human in the loop](human-in-the-loop.md).

**Headline metrics** — read together, never singly. Definitions are fixed; thresholds are the adopter's to tune.

| Metric | Definition |
|---|---|
| Cost per merged PR | Ledger-aggregated spend across every session that touched the item, rework included, divided by PRs clearing the gate; by work type and by seat configuration. |
| Change-failure rate | Merges followed by a revert, hotfix, or incident. |
| Escaped defects | Defects found in production, per merged PR. |
| Human touches per PR | The owner's interventions per PR — the attention cost, counted. |
| Autonomy rate | The fast-path share of intake. |
| Deterministic share | Factory operations running as deterministic scripted steps versus live agent turns. It should climb. |

Cost is never reported without outcome counters: a cheap configuration that ships defects must read as expensive in the same glance.

A note on running cost: what a factory costs to run varies widely — with the models chosen, the seat configurations, and how much runs in parallel — so this model publishes no figures. Two shapes hold regardless of the bill: a single long-running thread is the largest unit of spend, so checkpoint and restart marathon sessions instead of letting them grow; and parallel seats multiply spend roughly linearly, which is one more reason the planning budget is spent deliberately. Cost per merged PR is the number that says whether the factory is getting cheaper or dearer per shipped change.

## Where next

[Planning committee](planning-committee.md) · [Closing gate](closing-gate.md) · [Human in the loop](human-in-the-loop.md) · [Agent fleet](agent-fleet.md) · [The work record and attribution](work-log-and-attribution.md) · [Continuous improvement](continuous-improvement.md) · [App architecture pattern](app-architecture-pattern.md) · [Pattern reuse and deviation](pattern-reuse-and-deviation.md)
