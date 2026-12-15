# The closing gate

Every pull request passes the same gate, in the same order, and nothing reaches production except through a merge. A failure at any station sends the work back to build, never forward. The gate is deterministic machinery wrapped around cognitive review: the order, the required checks, and the caps are data, not judgment.

```mermaid
flowchart LR
    S1[Security station] --> S2[Review bot, first pass] --> S3[Holdout verification] --> S4[Peer review] --> S5[Human review] --> S6[Review bot, final pass] --> S7[Merge]
    S1 -. failure .-> BACK[Back to build]
    S2 -. failure .-> BACK
    S3 -. failure .-> BACK
    S4 -. failure .-> BACK
    S5 -. failure .-> BACK
    S6 -. failure .-> BACK
```

## The stations, in order

1. **Security station** — blocking, in CI, before any review. Static analysis, a dependency audit, and a secrets scan, each a required check. Mechanical issues die here, before anyone spends attention.
2. **Review bot, first pass** — an automated reviewer clears mechanical and stylistic issues before humans and peers spend attention. Both passes are one role: an automated reviewer that comments on the pull request. CodeRabbit is a reference choice; any reviewer that can run both passes fills the role. The gate depends on the two passes, not on one vendor.
3. **Holdout verification** *(advanced — specified, not yet proven in operation)* — browser-driven scenarios covering the app's core user journeys, stored outside the coding agents' edit reach. A check the builder can see and edit is a check the builder can satisfy. A holdout failure is a blocker, never a pass-by-default.
4. **Peer review** — a seat of a different model lineage from the executing seat. This station is full strength. It is not sampled, skipped for small changes, or made advisory.
5. **Human review** — the owner, on the [closing packet](#the-closing-packet), not on a raw diff.
6. **Review bot, final pass** — re-checks whatever the review rounds changed. Fix-ups made after peer review are the least-reviewed code in the pipeline, and the final pass guards exactly that seam.
7. **Merge** — the ruleset requires a pull request, required checks green, and no force pushes. Approval is the owner's, or, for a qualifying fast-path item, a risk-tiered approver check (below).

The application's own test suite runs on every PR as a required check alongside the security station.

## The gate order is data, not prose

The stations and their required checks are defined in a **versioned gate definition** in the repo, and mirrored into the git host's ruleset as required status checks. Prose describes; the definition enforces. A scheduled **drift check** compares the documentation against the live ruleset, CI configuration, and review-bot configuration; disagreements land in the needs-attention queue.

### Gotcha: use the bare check-run name

When you add a required check to a ruleset, the context must be the **bare check-run name** — the job's own name, character for character — not the form the checks list prints. CI workflows commonly have a display name, and the checks list shows `CI / tests`; the check run itself is named `tests`. A ruleset context copied from the printed `CI / tests` form never matches the check run, so the requirement sits pending forever even after the job is green. Name jobs with stable ids, put the bare names in the gate definition, and note the rule in the workflow's header comment so the next editor does not repeat the mistake.

## Loops have an exit

Send-backs are capped at **three rounds per PR**. On the third send-back the item escalates to the owner with the full loop history attached instead of cycling again. A loop with no exit only spends money. Send-backs carry the diagnostics bundle for the checks that failed, so a fix-up round starts from evidence, not from a red X.

## Peer review across lineages

The peer reviewer differs in model lineage from the executing seat. A single lineage reviewing its own output shares its blind spots; a different lineage is what makes the check independent. Peer review is a full-strength station of the gate, never an optimization target: it is not sampled, skipped, or weakened when the queue is long. Risk-tiered merging, below, does not skip it.

## The closing packet

The [committee report](planning-committee.md) packages the opening decision; the human-review station gets the mirror image. Before a PR reaches the owner, a seat assembles one **closing packet**: what changed and why, the gate history so far, the verification evidence, and the open risks. The packet shows, not tells. Evidence includes holdout browser captures whenever the UI changed (once holdout verification is in place), the diff in context, and test results. The owner's review is a decision on a packet, not a read of a raw diff — the same discipline the committee report applies at the front of the line, applied at the back. The template is [templates/closing-packet.md](../../templates/closing-packet.md).

## Risk-tiered merging

Approval to merge is the owner's by default. An optional tier lets a work item skip the owner's *pre-merge* approval once the full gate has passed, when it:

- was routed to the fast path, **and**
- meets the mechanical low-risk criteria: diff under a configured PR-size cap, no database migrations, no auth, payments, or credentials surface touched, no new external integrations.

The risk call is made against those criteria only, never by judgment, and the approver check is performed by a seat of a **different lineage** from the executing seat. The closing packet is still produced and posted to the needs-attention queue so the owner reviews the merge after the fact, and the merge must be cleanly revertible. Risk-tiered merging never covers the operations that stay human (see [human in the loop](human-in-the-loop.md)).

The criteria thresholds — the PR-size cap above all — are the adopter's to set, and are best calibrated from the factory's own track record: the eval suite (see [continuous improvement](continuous-improvement.md)) measures them, so the tier widens or narrows on evidence rather than feel. A new adopter with no track record should leave the tier off.

## Merge, deploy, observe

Merge deploys; production reports back to the oversight board. A production incident or post-deploy failure auto-files a labelled work item and appends to the project's lessons file (see [continuous improvement](continuous-improvement.md)).

## Reconciled practice

The gate has no platform pull-request preview step. Evidence in the packet comes from CI results and, where holdout verification exists, its captures. A preview environment may be added as an optional evidence source where a platform provides one, but it is not part of the gate.
