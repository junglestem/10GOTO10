# Pattern reuse and deviation

How the factory keeps many apps consistent without a long list of rules that agents have to remember. Standards live in one normative place, bind every agent tier, and change through a procedure that is not finished until the documentation sweep is done. Deviations are visible, scoped, and temporary.

## Reference implementation and derived children

One application is the **reference implementation** of the [app architecture pattern](app-architecture-pattern.md): a small, real, tested app that demonstrates every standard. New apps are **derived children** — composed from it by choosing which modules to install. The reference carries a single **pattern version**; each derived app records the pattern version it was derived from.

On a standards change, security and correctness amendments propagate to all derived apps **mandatorily**, as work items. Pattern improvements are **opt-in** per app, decided at the roadmap-and-intake review.

## The standards document

Standards live in a single normative document in the repo, linked from the front door. It is normative; the rest of the wiki is descriptive background. Where an agent cannot tell whether a page is a rule, the standards document wins and the ambiguity is reported as a defect.

Each standard is one entry with: a stable ID (for example `<AREA>-<NN>`), a title, a tier, a status (`current`, `deprecated`, `removed`), the rule in one or two sentences, the reason, a pointer to where the reference implementation demonstrates it, and a list of live exceptions.

The document also carries the **capability inventory**: what the pattern already provides (auth, billing hooks, background jobs, integration adapters, notifications, admin, the services seam). Feature proposals are checked against this inventory before anything new is built.

## The binding paragraph

Every repo's agent entry file ([templates/agents-md-snippet.md](../../templates/agents-md-snippet.md)) carries a short paragraph, verbatim, ahead of its pointer to the docs index: the standards document binds this work; read the standards that apply before planning or coding; standards are followed as written; a deviation without an approved exception on record is a defect; if a standard blocks the work, stop and escalate.

- Every execution spec lists the standard IDs that apply to the work item. The pull request records conformance or names the exception relied on.
- Where a standard can be enforced mechanically (import contracts, CI checks, scaffold templates), it is. A generator that starts conformant outranks a document that hopes.

## Design plumb line

Use **Plaid for pattern and the Laws of UX (LUX) for law**. Measure layout,
spacing, typography, and component construction against the adopted pattern.
Use the Laws of UX to check how people perceive and use the result. Turn
applicable findings into testable local standards with stable IDs in the
standards register.

Measure every UI or UX change. The brief names the applicable pattern and
usability standards, the behaviors to check, and the states those checks cover.
The UI review verdict names each standard measured, records the observed
result, and points to the evidence, such as a rendered state, a measured
interaction, or a task test. Variance from an adopted standard is a defect
unless an approved exception covers it. Cite that exception in the verdict.
When a usability finding challenges an adopted pattern, bring the evidence
to the owner for a ruling and record the decision in the register.

When usability principles pull in different directions and the register and
owner rulings leave the choice open, weigh task completion without misleading
the user first, then predictable outcomes, proportionate effort, and the
quality of the experience through completion. Function takes precedence over
appearance. Resolve a remaining tie with the smallest test that can answer the
question with a real user.

## Roles

- **Conductor.** Keeps the standards document current; bounces non-conforming specs before dispatch; tracks exceptions and their expiries; runs a standards-versus-code audit (sampled merged PRs against the standards) as a standing item at the roadmap-and-intake review, with drift filed as work items.
- **Committee.** Before voting on any proposal, checks it two ways: does it conflict with a current standard, and does the capability inventory already provide it. A conflict does not kill the idea — it converts it into a standards-change proposal, a separate work item. The committee recommends standards changes and operational-tier exceptions; it does not silently absorb either into feature work.
- **Workers.** A standard that blocks the task, a needed deviation, or a disagreement between documentation and the reference implementation is a **stop-and-escalate**, never an improvisation. Workers never grant exceptions.

## Two tiers of lock

- **Constitutional** — architecture pattern, security, the services seam, data-integrity rules. Changes require the owner's approval, at the highest closing-gate tier.
- **Operational** — naming, formatting, library and tooling choices. The committee may amend these; every amendment is a decision record. The owner may strike any operational amendment at roadmap review.

## Changing a standard

A standards change is its own work item: a committee proposal stating the problem with the current standard and the replacement in full, approval per the tier, then implementation. The change is **not done** until the documentation sweep is done:

1. The standards entry is updated (or the old entry marked `deprecated` with a "superseded by" link, then `removed` once nothing cites it).
2. Every document that teaches the old pattern is revised or struck — wiki pages, workflow docs, templates, committee-report boilerplate.
3. The reference implementation is brought into agreement, or a work item to do so is filed and linked from the entry.
4. A search across all factory repos for the old standard's ID and the deprecated pattern's name returns nothing live.
5. Live exceptions against the old standard are re-decided: conform, renew against the new standard, or convert.

A standards change is also not done until the reference implementation conforms and is tagged at the new pattern version.

## Documentation versus reference implementation

A disagreement between the documentation and the reference implementation is a **defect**. Neither side wins by default. Work that touches the disagreement stops; the disagreement goes to human review and the owner's approval; the losing side is then fixed so the two agree. Design consistency is only achievable when documentation and reference say the same thing.

## Exceptions

An exception is a sanctioned, recorded deviation from one standard, for one case. It exists so that necessary deviations are visible, scoped, and temporary instead of invisible and permanent.

- **Record.** One entry filed with the standard it bends: the standard's ID, the app and scope, the concrete constraint forcing the deviation, the approver, and an expiry date or a revisit trigger.
- **Scope.** One case only. An exception is explicitly not a precedent; another app with the same problem files its own exception or proposes a standards change.
- **Approval follows the tier.** Bending a constitutional standard requires the owner's approval. Bending an operational standard may be approved by the committee, logged, subject to the owner's roadmap-review veto.
- **Expiry.** Expired exceptions surface automatically at the roadmap-and-intake review: renew with a fresh reason, convert into a standards-change proposal, or fix the code to conform. No silent renewals.
- **The three-exception sensor.** A standard that collects three exceptions is presumed wrong for the real world: it automatically becomes a standards-change proposal on the roadmap agenda.

## Conflicts between standards

Precedence between conflicting standards is not defined by the model. Interim handling: a conflict between standards is escalated as a decision item for human review — it is never resolved at worker or committee level by argument, and no subjective argument may override the pattern.


## Removal is a change like any other

Removing a capability — a feature, an integration, a page — goes through the same gate as adding one. The removal is complete when the capability is gone from the code, the configuration, the documentation, and every reference to it, and the closing packet shows the search that proves it: the capability's names and identifiers, searched across every repository it touched, returning nothing the change did not intend to leave. A reference left behind is a zombie — something that still polls, still documents, or still bills for a thing that no longer exists.
