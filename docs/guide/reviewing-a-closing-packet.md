# Reviewing a closing packet

By the time a pull request reaches you, it has passed the security station, the review bot's first pass, any holdout verification, and peer review by a different lineage. Your station is the human decision. You make it on a **closing packet**, not on a raw diff. The template is [templates/closing-packet.md](../../templates/closing-packet.md); the model is in [closing gate](../model/closing-gate.md).

## What a packet shows

- **What changed and why** — linked to the work item and the approved committee report.
- **Gate history** — each station passed so far, in order, with any send-back rounds.
- **Verification evidence** — test results, and for UI changes the holdout browser captures where that verification exists.
- **Open risks** — what the packet's author is still unsure about.

## How to review

1. **Intent.** Does the summary match the approved report? Anything built that was out of scope, or missing from scope?
2. **Acceptance criteria.** For each numbered criterion, does the evidence show it satisfied? Evidence that shows rather than tells is the standard; an assertion with no evidence is a gap.
3. **Gate history.** All stations present and in order? Any station skipped, waived, or passed by default? A holdout failure is a blocker, never a pass.
4. **Rework.** How many send-backs? Were the fix-ups re-checked by the final review-bot pass? Fix-ups are the least-reviewed code in the pipeline.
5. **Open risks.** Decide each: accept, require a follow-up work item, or block the merge.
6. **Sensitive surfaces.** Database migrations, authentication, payments, credentials, new external integrations — these always deserve your own attention.
7. **Pattern and conformance.** The pull request should attest conformance to the standards or name the exception relied on. There is no work-log sign-out to check.
8. **Revertibility.** Could this merge be cleanly reverted if it goes wrong?

## Decisions

- **Approve.** The conductor places the PR in the merge queue; merge when told, in the order given.
- **Send back.** Name what must change. The diagnostics for the failed point travel with it, so the next round starts from evidence.
- **Escalate or redirect.** If the packet reveals the plan itself was wrong, say so; the conductor returns the item to planning.

## The send-back cap

Send-backs are capped at **three rounds per PR**. On the third, the item escalates to you with the full loop history instead of cycling again. When it does, do not send it back a fourth time by reflex: read the loop history, decide whether the spec, the seat, or the criteria are the problem, and redirect accordingly.

## After the fact: risk-tiered merges

If risk-tiered merging is enabled, qualifying fast-path items may merge on a different-lineage approver check without your pre-merge approval. A packet still lands in the needs-attention queue; review it afterward, and revert if it does not hold up. Raise that tier's thresholds only when the track record supports it.
