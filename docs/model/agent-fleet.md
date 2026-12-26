# The agent fleet

The machinery that runs the factory: one conductor, one fleet host, a record-and-gate layer, and the production platforms the factory ships to. This page describes each layer by its role. Any concrete tool is a reference choice; the roles are the model.

## Component diagram

```mermaid
flowchart LR
    subgraph View["Owner — viewports only, never hosts"]
        CHAT["Front-door chat<br/>single front door · approvals"]
        CPV["Control-plane client<br/>control-plane view<br/>threads · approvals · usage"]
    end

    COND["Conductor<br/>chief of staff · committee chair<br/>not a worker seat"]

    subgraph Host["Fleet host (private network only)"]
        EDGE["Edge<br/>webhook listener · event bus"]
        subgraph Control["Control plane"]
            COMM["Committee seats (threads)<br/>distinct lineages · native harnesses"]
            WORK["Worker execution<br/>isolated worktree threads<br/>fresh workspace · task-scoped credentials"]
            QA["QA instances<br/>per-task instance + port<br/>private network only"]
        end
        DET["Deterministic layer<br/>typed, repeatable workflows<br/>vaulted secrets · audit trail"]
        GITCLI["git client<br/>as the machine account<br/>(push, not admin)"]
    end

    subgraph Record["Record & gate — the git host"]
        REPOS["Repositories"]
        CI["CI<br/>test suite + security station on every PR"]
        BOT["Review bot<br/>two passes at the gate"]
        RULES["Rulesets on main<br/>PR + approval · required checks<br/>force pushes blocked"]
    end

    PROD["Production — per app, by shape"]
    BOARD["Oversight board<br/>ONE intake shape per app<br/>per-platform adapters fill it"]

    CHAT <--> COND
    CPV -. "viewport" .-> Control
    COND -->|"dispatches via the control plane's agent interface"| Control
    COND -->|"fires workflows"| DET
    EDGE -->|"hands events to the conductor<br/>or fires a workflow<br/>(never prompts workers directly)"| COND
    EDGE --> DET
    WORK --> GITCLI --> REPOS
    COMM --> GITCLI
    QA -. "tests before PR" .-> WORK
    REPOS --> CI
    REPOS --> BOT
    CI --> RULES
    BOT --> RULES
    RULES -->|"merge"| PROD
    PROD --> BOARD
    BOARD -->|"alerts (incl. missed backups)"| COND
```

## What each layer is for

| Layer | Job |
|---|---|
| **Conductor** | The owner's chief of staff — "conductor" and "chief of staff" are synonymous in this model, and the conductor also chairs the planning committee. Single front door: intake, committee chair, dispatch, reporting, approvals in the front-door chat. Continuity lives in the repos — losing the conductor is a slowdown, not a single point of failure. |
| **Edge** | Always-on listener: webhooks, schedules, alerts. Hands events to the conductor or fires a deterministic workflow — never prompts workers directly. |
| **Control plane** | Runs every seat in its native harness: threads, worktrees, per-turn checkpoints, approvals, usage accounting, one multi-host view. Committee and conductor work runs as threads; worker execution runs in isolated worktree threads. The conductor drives it through its agent interface — *supervised* approval mode for the conductor's own threads, *auto-accept* only for isolated worktree workers. Approvals stay client-side. |
| **Deterministic layer** | Typed, repeatable workflows for the factory's own build, test, and release steps, run at little or no model cost, with vaulted secrets and an audit trail. Application workflows belong to the application, not to this layer. |
| **Seats** | See below. |
| **Record** | The git host. Issues and PRs are the coordination surface; all agent communication stays human-readable there. |
| **Gate** | See [closing gate](closing-gate.md). |
| **Gate definition** | The enforceable layer — gate stations and required checks — defined as data in a versioned file and mirrored into the ruleset. The docs cite it as canonical for everything mechanical. A scheduled drift check compares claims against reality. |
| **Production** | Per app, by shape. The platform path varies; the rule that only a merge reaches it does not. |
| **Oversight** | One board: deploy state, CI/PR health, health, backup status per app. One intake shape; per-platform adapters; never fabricate a field. Backup *completion* is monitored. |

## Seats

A **seat** is a configuration: model × harness × effort. Seats are drawn from at least two, ideally three, distinct model lineages, each running in its native harness under the control plane. The conductor dispatches across those lineages by measured load and capability, not by a standing preference for one vendor. Roster is chosen directly, not by a bake-off; configurations are scored by outcomes in [the work record](work-log-and-attribution.md), not by token price.

- **Committee seats** plan and vote, as threads. They do not work as builders on the item they planned.
- **Worker seats** execute approved specs. The conductor chooses the configuration by measured load and capability.
- The conductor is neither: it chairs, dispatches, and surfaces approvals, and does not work as a seat.

Lessons about running seats under a control plane that carry across implementations:

- **Authenticate seats through each vendor's own command-line login first.** In-app browser sign-in flows can dead-end on the wrong machine or the wrong plan; the CLI login is the reliable path.
- **Approval enforcement is per tool class, not per seat.** Shell commands and file writes ask; native read tools do not. Seats differ in how many approvals the same read-only task triggers, so human touches per task is a real per-seat metric.
- **Not every integration reports usage or exposes rewind.** Check, per seat, that usage is actually recorded before relying on the cost ledger for it.
- **A permission cap set in a client is per-device, not server-enforced**, unless the control plane has a server-side policy. Verify where the cap actually lives.

## Scheduling

- **Reserve shared surfaces.** Files, registries, and schemas that several work items touch get one live seat at a time. Run disjoint work in parallel. Check overlap before dispatch.
- **Schedule around verification.** When CI takes longer than coding, its runtime sets the pace. Freeze the PR head while CI runs. After a failure, batch the fixes before pushing once, since each new head starts verification over.
- **Allow write-ahead.** A worker can prepare a local stack on an in-flight PR while checks run. Give each shared surface one push-and-verify turn at a time.
- **Rebase a shared stack in order.** Rebase one PR onto main, merge it through the gate, and rebase the next onto the new main.
- **Keep the live roster to the workers doing current work.** Duplicate seats on a PR, finished or stale threads, and idle seats signal loss of control. Cull them immediately.
- **Place each worker by measured load.** At dispatch, check every eligible fleet host. Use the least-loaded one and break ties by repo affinity.

## Dispatch flow

```mermaid
sequenceDiagram
    autonumber
    participant E as Event<br/>(webhook, schedule, alert)
    participant N as Edge
    participant R as Conductor
    participant C as Committee seats
    participant W as Worker thread<br/>(isolated worktree)
    participant G as Git host (PR + gate)
    participant P as Production

    E->>N: event arrives
    N->>R: hand off (or fire a deterministic workflow)
    R->>C: planning — competing approaches
    C-->>R: vote · execution spec
    R->>W: dispatch spec via the control plane
    W->>W: build + dev-loop tests in worktree
    W->>G: pull request (as the machine account)
    G->>G: CI + review bot + reviews
    Note over G: merge needs the owner's approval<br/>(ruleset); risk-tiered fast-path merges excepted
    G->>P: deploy on merge
    P-->>R: oversight intake — health, backups
    R-->>R: cost aggregated from harness ledgers
```

## Trust and identity boundaries

- **The fleet works as itself.** Git and the git host on the fleet host run as a machine account — collaborator with push, never admin — never as the owner's personal account. Any step that depends on which account is signed in names the account, the window, and the on-screen check before the step.
- **Secrets live in vaults, never in repos.** The deterministic layer's vault and per-service key files on the host; docs say where credentials live, never their values.
- **Worker execution runs untrusted input in isolation.** The worker layer reads intake text and holds the broadest tool access. Worker threads run in a fresh worktree per task, with only the credentials that task needs, no production credentials reachable from the worker layer, and provider keys held outside the workspace. The reason is a lesson learned the hard way: hard-coded credentials turned up in a codebase the fleet works on, under rules that already said secrets live in vaults — isolation that depends on every agent obeying every rule on every run is not isolation.
- **The host is private-network-only.** The edge and QA instances bind to localhost and the private-network address; nothing on the bench is publicly exposed.
- **Backups:** the fleet host is backed up locally and offsite, and restore tests run on a schedule.
- **Approvals surface in one place** — the front-door chat.

### Isolation tiers

1. **Worktree threads** *(baseline — proven in operation)*: a fresh workspace per task, task-scoped credentials, provider keys outside the workspace, no production credentials reachable.
2. **Per-task containers** *(advanced — specified, not yet proven)*: the same boundary hardened with a container per task. A lighter sandbox tier on the same host, with full-access speed inside the boundary, is a candidate to evaluate before a full container platform. Adopt a tier only when [the work record](work-log-and-attribution.md) shows the lower tier is not enough.

## Oversight

The oversight board has one principle: **one intake shape per app, filled by per-platform adapters, and never a fabricated field.** Where a platform cannot report a value honestly (a managed service with no backup API, say), the board shows that it cannot, and relies on outside checks. Where an app is a stack of parts, health is reported per level and rolls up without hiding which level is hurting. The board sends alerts — including missed backups — back to the conductor.

## What a worker session carries

When a brief invokes a shared skill, playbook, or tool, follow the [canonical artifact and dispatch rules](overview.md#canonical-artifacts-and-dispatch).

Dispatch carries two standing companions: the diagnostics bundle (when the item came from an incident or failing check) and the product's compiled **context brief** from its repo wiki — the maintained synthesis a seat reads instead of re-deriving the product's context from raw sources. The record of the work is the pull request, its review verdict comments, and the queue state (see [the work record](work-log-and-attribution.md)). A dispatch does not open a work log.

Committee and conductor threads are never closed early while working or blocked. A thread's work is **Cleared** when its PR has passed the review bot's final pass and peer review with nothing outstanding. Approval and merge are not part of clearance. Cleared threads are archived after the closing review, multi-agent sessions together.
