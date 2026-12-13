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


## Keeping the pipeline fast — bottlenecks and fixes

CI capacity is factory-floor capacity: when checks queue, everything downstream — review, merge, deploy — waits. Each known bottleneck below states the problem first, then the fix. None of the fixes touch the gate itself; they keep the floor moving under it.

### Runner concurrency caps parallel work

**Problem:** Every pull request fires the full check set concurrently, and one runner process executes exactly one job at a time. The fleet size therefore caps how many pull requests can be under test at once; the rest queue, and merge-ready work waits on runner slots rather than on any human or defect.

**Fix:** Add runner processes on the existing hosts before reaching for new hardware — a host usually has idle cores long before it runs out of runner slots. Register each runner with the full label set its jobs pin (see the label bottleneck below). Registration tokens require an admin-capable credential the machine account does not hold; the owner mints them, and they are short-lived and not machine-bound, so one host's owner login can mint for another. Watch the real ceilings as the fleet grows: host memory (the test job is the heavy one) and scratch space (see below). When a host itself is the ceiling, resize it — memory first.

### Balance seats by measured load

**Problem:** Seat placement by habit or repo affinity piles work onto one host while the other idles — and the right answer flips fast. A standing "prefer host B" rule can make that host the bottleneck within hours of a busy day, while the other host, freshly resized, sits nearly idle.

**Fix:** Before launching any new thread, check the current load on each host and place the seat on the lighter one; repo affinity is a tiebreaker only. Re-check at every dispatch rather than once a day: measured load, not a standing preference, decides placement.

### The test job is the long pole

**Problem:** Of the concurrent check jobs, the test suite runs several times longer than the security jobs, so every pull request's cycle time is the test job's time — and every rebase re-pays it in full.

**Fix:** Parallelize inside the job (the reference stack runs its test framework's parallel mode) rather than splitting the suite across jobs, which multiplies runner demand. Measure the job's duration per repo on a standing cadence — the daily factory report carries it — so growth is a visible trend, not a surprise.

### The rebase cascade multiplies demand

**Problem:** Wave-style work — many pull requests from one effort — tends to touch the same shared registry files: a module index, its tests, its notices, its docs. Every merge then knocks the remaining pull requests into conflict, every rebase re-fires the whole check set, and demand, not capacity, becomes half the queueing.

**Fix:** Stay the course on short-lived waves. Do not build integration branches or refactor the registry for a wave that drains in days — that is more work than the contention costs. Hold low-priority pull requests out of the churn by an owner ruling instead of burning fix rounds rebasing them daily, and rebase the held set once against the settled main. Resolve conflicts on the shared files by union: both sides' entries survive. Reserve batching and integration branches for genuinely long-lived parallel work, where the arithmetic reverses.

### Scratch space exhaustion kills jobs silently

**Problem:** Agent work leaves scratch behind — virtual environments, throwaway databases — and on hosts where the scratch filesystem is a small memory-backed volume it fills until jobs die with disk-quota errors and seats report blocked with no work done. A capacity failure presents as a code failure.

**Fix:** A scheduled sweep on every host: scratch matching the known shapes (by name, or by a marker file inside) is removed on an age gate, the gate tightens automatically as the volume fills, and the sweep warns on files owned by the wrong user under the runners' work directories — a job that runs as root poisons its workspace for the runner user, so job containers run at the runner's own uid.

### Label mismatch queues a job forever

**Problem:** A job pinned to a label set no registered runner carries is never picked up. It sits queued forever while its sibling jobs — pinned to a smaller label set — run fine and mask the gap, so the pull request shows most checks green and one eternally pending.

**Fix:** Register every runner with the full label set from the start. Changing a runner's labels requires the full cycle — stop and uninstall the service, remove the registration, configure fresh, reinstall and start; an in-place replace is rejected once a service exists.

### Collateral pushes invalidate reviewed heads

**Problem:** A review verdict and a green check run are evidence about one exact head. Anything that pushes to the pull request's branch after that evidence lands — a session record committed by the reviewer is the classic case — moves the head and voids both, restarting the cycle. The push costs the pipeline a full round and buys the record nothing it reads later.

**Fix:** A review seat never pushes to the branch it reviews. Its verdict is a comment naming the head it reviewed, and that comment is the record. Session bookkeeping, where a factory keeps it at all, lives off the pull request branch. The pull request, its verdict comments, and the queue's state are the record of the work.

### Peer review is load-bearing

**Problem:** When heads keep moving and review rounds burn on rebases, the review step itself starts to look like the bottleneck, and the tempting optimization is to weaken it — make it advisory, sample it, skip it for small changes.

**Fix:** Never. Peer review is a critical step of the gate, not an optimization target: it catches defects the checks cannot, including defects in work whose checks are green. Optimize everything around it — the collateral-push rule above, cheap confirmation reviews after mechanical rebases, verdicts recorded as comments — and leave the step at full strength.


## Last-resort access

Every shipped application carries a local break-glass account: provisioned out-of-band at deploy time, its credential held in the vault, never federated and never synced, and its use logged and alerted. It exists for the day the identity provider is the thing that is broken — the owner is never locked out of their own system by an outage in the system that issues logins.
