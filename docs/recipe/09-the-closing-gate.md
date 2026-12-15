# Stage 9 — The closing gate

**Label: baseline** overall (proven in operation), with **holdout verification ADVANCED** (specified, not yet proven) and risk-tiered merging optional. Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

The fixed sequence every PR passes before merge, enforced by machinery rather than by convention. Read [the closing gate](../model/closing-gate.md) first; this stage builds it.

## Steps

1. **Write the gate definition.** Create a versioned file in the repo that lists the stations, their order, and the required check names as data: security station, review bot first pass, holdout verification, peer review, human review, review bot final pass, merge. Prose describes the gate; this file defines it.
2. **Add the CI workflow.** Start from [../../templates/ci-gate/github-actions-django-ci.yml](../../templates/ci-gate/github-actions-django-ci.yml) (the template is a reference; adapt it to your stack). The application's test suite runs on every PR.
3. **Add the blocking security station.** Three separate jobs, each a required check, running before any review: **static analysis**, a **dependency audit**, and a **secrets scan**. Give each a stable job id.
4. **Wire the review bot, two passes.** First pass clears mechanical issues before anyone spends attention. The final pass re-checks whatever the review rounds changed, because fix-ups after peer review are the least-reviewed code in the pipeline. CodeRabbit is a reference choice. Any automated reviewer that comments on the pull request and can run both passes fills the role — the gate depends on the two passes, not one vendor.
5. **Set up peer review across lineages, at full strength.** The peer reviewer is a seat from a different model lineage than the executing seat. Make the gate refuse an approval from the executor's own lineage. Peer review is a station of the gate, never an optimization target: do not sample it, skip it for small changes, or make it advisory. Risk-tiered merging does not skip it.
6. **Add holdout verification (ADVANCED).** Browser-driven scenarios for the app's core user journeys, stored where the coding agents cannot read or edit them, with failure as a hard blocker. Specified but not yet proven in operation: adopt it after the baseline gate is working, and expect to learn things the model does not yet say.
7. **Define the human closing packet.** Use [../../templates/closing-packet.md](../../templates/closing-packet.md). A seat assembles one packet per PR: what changed and why, gate history, verification evidence, open risks. The owner decides on the packet, not on a raw diff.
8. **Mirror the gate into the ruleset.** On `main`: a pull request is required, the required checks are green, no force pushes, and an approval is required. Generate or hand-copy the required-check list from the gate definition so the two cannot disagree.
9. **Set the send-back cap.** Three rounds per PR. On the third send-back the item escalates to the owner with the full loop history rather than cycling again. Send-backs carry the diagnostics bundle for the checks that failed.
10. **Add the drift check.** A scheduled job compares the gate definition and the docs against the live ruleset, CI configuration, and review-bot configuration; disagreements land in the needs-attention queue.
11. **Leave risk-tiered merging off.** It is optional. Its criteria (fast-path routing, diff under a PR-size cap, no migrations, no auth/payments/credentials surface, no new external integrations; approver check by a different lineage; cleanly revertible; packet reviewed after the fact) need a track record to calibrate. Enable it later, deliberately (see [stage 12](12-run-it.md)).

## Schedule verification

When CI takes longer than coding, let it set the pace. Freeze the PR head while CI runs. Push fixes after a failure, in one batch, because every head change restarts verification. While checks run, workers can write ahead locally on an in-flight PR or work on disjoint surfaces. Give each shared surface one push-and-verify turn at a time.

When a merge conflicts with a stack of PRs touching the same files, rebase the first onto main and take it through the gate and merge. Rebase the next onto the new main and repeat. See [scheduling](../model/agent-fleet.md#scheduling).

## The bare-check-run-name gotcha

When you add a required check to the ruleset, use the **bare check-run name** — the job's own name, character for character. The checks list on a PR prints the workflow's display name in front of the job, such as `CI / tests`, but the check run itself is named `tests`. A ruleset context copied from the printed `CI / tests` form never matches, so the requirement sits pending even after the job is green. Put the bare names in the gate definition and note the rule in the workflow's header comment.

## Decisions

- Which tools fill the static-analysis, dependency-audit, secrets-scan, and review-bot roles.
- Whether the first release of the gate includes holdout verification, or waits (the recipe recommends waiting).
- The PR-size cap, if you later enable risk-tiered merging.

## Pitfalls

- Required-check names that do not match (above).
- A security station that is advisory instead of blocking.
- Holdout scenarios stored where the builder can edit them: a check the builder can edit is a check the builder can satisfy.
- Peer review by the same lineage as the executor.
- Treating peer review as the step to weaken when rebases pile up. Leave it at full strength.
- No exit on the send-back loop.
- Documenting a pull-request preview step you do not have. The gate has none.

**Done when** a deliberately defective PR is stopped at the right station — for example, a seeded secret stops at the secrets scan, a failing test stops at CI, a vulnerable dependency stops at the audit — and a clean PR passes every station in order, collects its approval, and merges.

This stage builds the CI half of the pipeline. The full surface — runners, merge-driven deployment, verification, the deploy watch, rollback — is walked end to end in the guide: [CI/CD — from pull request to production](../guide/cicd.md).

Next: [Stage 10 — The app pattern](10-the-app-pattern.md).
