# Closing packet — <PR title>

<!-- Assembled by a seat before the PR reaches the owner. The owner's review is
     a decision on this packet, not a read of a raw diff. Show, don't tell. -->

- **PR:** <link>
- **Work item:** <link> · **Committee report:** <link, or "fast path">
- **Session:** <session-id> (and any rework sessions)
- **Lane:** fast path · full committee
- **Send-back rounds so far:** <0–3> of 3

## What changed and why

<Two to five sentences: the outcome, in terms of the acceptance criteria. Then a
short list of the notable changes, each tied to the criterion it satisfies.>

| Acceptance criterion | Satisfied by | Evidence |
|---|---|---|
| AC-1 | <change> | <test, capture, or link> |

## Gate history

| Station | Result | Notes |
|---|---|---|
| Security station (static analysis, dependency audit, secrets scan) | pass · fail | <link to checks> |
| Application test suite | pass · fail | <link> |
| Review bot, first pass | pass · fail | <findings addressed> |
| Holdout verification *(advanced; omit if not yet in place)* | pass · fail · n/a | <link to captures> |
| Peer review (<other lineage>) | approve · changes | <summary> |
| Review bot, final pass | pending · pass | <covers fix-ups made after peer review> |

## Verification evidence

- <Test results, before/after captures when the UI changed, logs, benchmark, as relevant.>

## Risk

- **Risk-tier criteria** (only if risk-tiered merging is in use): diff under the size cap · no migrations · no auth/payments/credentials surface · no new external integrations — <met · not met>
- **Cleanly revertible:** yes · no — <how>

## Open risks

- <Anything the owner should weigh: known gaps, follow-up items filed, assumptions.>

## Decision

- **Owner:** Approve — merge · Send back (round <n>) — <what> · Escalate
- **Merge order (from the queue):** <position, and what it deconflicts with>
