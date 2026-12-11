# CI/CD — from pull request to production

The full surface a change travels after the plan is approved: continuous integration on every pull request, the gate's required checks, and continuous deployment from merge to a verified production state. [Stage 9](../recipe/09-the-closing-gate.md) builds the CI half; this page covers the whole pipeline, including the half after merge that most setups leave to chance. The reference platform is Render (see the [overview](../model/overview.md)); the shapes are what matter.

## The shape

One pipeline, no side doors. Code reaches production by exactly one route — pull request, checks, gate, merge, deploy — and nothing deploys by hand. If a change is in production, a merge put it there, and the record shows which one.

## Continuous integration

- **Every pull request runs the full check set**: the test suite plus the security station (static analysis, dependency audit, secrets scan), each as its own job with a stable id. The ruleset requires the **bare check-run names** — the job's own name, not the display form the checks list prints.
- **Runners are part of the fleet.** Hosted runners work; self-hosted runners on the fleet host keep CI inside the same trust boundary and cost shape as the seats. Either way, treat runner capacity as finite: a burst of pushes queues runs, and a queue is saturation, not a hang. Know what your runners are doing before debugging a "stuck" check.
- **Checks are the gate's evidence.** A PR is merge-ready only when its checks have completed green on its current head — a new push restarts the evidence, and approvals recorded against an older head do not carry over.

## The merge is the deploy trigger

Merging to `main` deploys. There is no separate release step and no deploy button in the normal path: the platform watches the branch, and the merge commit is what production runs. This is why the gate sits where it does — everything production will ever see has already passed it.

## The blueprint — infrastructure as code

Each app's production shape is declared in a **blueprint file kept in the repo** (the reference skeleton is [templates/deploy/render-blueprint.yaml](../../templates/deploy/render-blueprint.yaml)):

- **The service inventory**: typically a web service, a background worker, scheduled jobs, and any private services (reachable only inside the platform's private network — the natural home for internal relays and collectors).
- **Pre-deploy steps** run before the new version serves: database migrations and any registration the app must perform, in the order the app requires.
- **Environment and secrets live in the platform**, never in the repo. The blueprint names the variables; the platform holds the values.
- **Sequencing is a real failure mode**: a service whose configuration references a credential must have that credential set *before* its first deploy, or the deploy fails in pre-deploy. When you register something new — a client, a service, an integration — set its secrets first, then deploy. The blueprint being "in sync" is a state to verify, not assume.

## Verification — a deploy is a claim

A deploy reporting success is a claim, not a fact. Verify it:

- **The deploy actually fired.** An auto-deploy that silently does not happen leaves production running yesterday's merge; check that a deploy exists for the merge commit.
- **Configuration is a deploy.** An environment-variable change takes effect only when the service redeploys — scheduled jobs included — so a configuration change is finished when the redeploy has run and the new value is verified live.
- **The new version is live and healthy.** The platform's deploy state says live; the app's health endpoint answers; a smoke pass over the surface the change touched behaves as the acceptance criteria said.
- **Scheduled jobs are part of the surface.** A merged change can break a cron job as easily as a page; job failures are deploy failures until proven otherwise.

## The deploy watch

Verification is a standing cadence, not a one-time step. A **deploy watch** — a scheduled job on the fleet — keeps the surface honest:

- It enumerates the platform's services and their latest deploys on a short cadence, and compares them against what the record says should be live.
- A failed or missed deploy gets a bounded response: a redeploy, a configuration fix the platform's API allows, and then it stops — repeated blind retries are not a strategy.
- A cause in the code becomes a **filed work item** in the owning repo, not just a notification. Deploy failures are work, with an owner and a history.
- What only a human can do in the platform's dashboard is escalated to the owner, named plainly. The watch never touches an operator's deliberate production configuration — a paused channel stays paused.

## Rollback

The first rollback is always the same move: **redeploy the previous known-good commit**. It needs no new code and no gate — restoring service outranks process. Fix forward when the previous version carries the same defect or the change included a migration the old code cannot run against; say which situation you are in before choosing. A rollback is filed like any other production event, with the merge that caused it named.

## Wiring a new capability

Capabilities reach production inert. A new integration or feature merges and deploys dark: it does nothing until it is wired, and wiring is a deliberate, one-at-a-time step.

1. **Wire the credentials.** The capability's keys are created in the provider's own console with the least privilege that works — read-only where the capability only reads — and placed through the vault into the deployment's configuration. Keys never travel through chat, mail, or the repository.
2. **Enable.** Turn the capability on for that deployment — its poll, its flag, its route.
3. **Verify end to end.** Prove real data flows: the first poll stages, the first answer cites it, the health surface agrees. Wiring is done when the capability works, not when the values are set.

A deployment's own service credentials are generated by the platform or the blueprint at provisioning time; no human ever types them. Owner-supplied third-party keys, placed through the vault, are the designed path for integrations — the two sit side by side without tension.

## Environments

- **Staging mirrors production's shape** — same blueprint, smaller scale — so the deploy path itself is rehearsed before it matters.
- **Per-deployment stacks** (one per client, where the product works that way) are stamped from the same blueprint. A deploy fix lands in the blueprint once and reaches every stack on its next merge; a fix made by hand in one stack's dashboard is drift, and drift is a defect.


## Last-resort access

Every shipped application carries a local break-glass account: provisioned out-of-band at deploy time, its credential held in the vault, never federated and never synced, and its use logged and alerted. It exists for the day the identity provider is the thing that is broken — the owner is never locked out of their own system by an outage in the system that issues logins.
