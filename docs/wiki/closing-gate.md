# Closing gate

**Summary**: Every pull request passes the same ordered stations — security station, review bot, holdout verification, peer review, human review, final review bot pass, merge — and a failure sends the work back to build, never forward.

**Sources**: [The closing gate](../model/closing-gate.md), [the factory model overview](../model/overview.md).

**Last updated**: 2026-12-15

---

## The stations

1. **Security station** — blocking, in CI: static analysis, dependency audit, secrets scan, plus the application's own tests.
2. **Review bot, first pass** — clears mechanical issues before attention is spent.
3. **Holdout verification** (advanced — specified, not yet proven) — core user journeys driven through a browser, stored outside the builders' edit reach.
4. **Peer review** — a seat of a different lineage from the executing seat. Full strength: not sampled, skipped, or made advisory, and not an optimization target.
5. **Human review** — the owner, on a closing packet rather than a raw diff.
6. **Review bot, final pass** — re-checks the review-round fix-ups.
7. **Merge** — pull request required, required checks green, no force pushes.

## Rules that make it a gate

- The order and required checks are data in a versioned gate definition, mirrored into the ruleset. Prose describes; the definition enforces. A scheduled drift check compares the two.
- Required check names in the ruleset must be the bare check-run name, not the `CI / <job>` form the checks list prints, or the requirement never clears.
- Send-backs cap at three rounds per PR; the third escalates to the owner with the full loop history.
- Peer review stays at full strength. Risk-tiered merging does not skip it. The review bot is a role, not one vendor: any automated reviewer that comments on the pull request and can run both passes fills it. CodeRabbit is a reference choice.
- A check the builder can see and edit is a check the builder can satisfy.
- There is no platform pull-request preview step in the gate.

## Risk-tiered merging

An optional tier: a fast-path item that meets mechanical low-risk criteria (under a configured size cap, no migrations, no auth/payments/credentials surface, no new external integrations) may merge on an approver check by a different-lineage seat. The packet is still reviewed after the fact and the merge must be revertible. Thresholds are the adopter's; leave the tier off until there is a track record.

## Related pages

- [Planning committee](planning-committee.md)
- [Human gates](human-gates.md)
- [Continuous improvement](continuous-improvement.md)
- [Factory process](factory-process.md)
- [Glossary](glossary.md)
