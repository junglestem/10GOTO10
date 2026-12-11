# Reviewing a committee report

The committee report is the front-end decision record. Your approval is the gate before any worker is dispatched, so this is where a few minutes of attention buys the most. The template is [templates/committee-report.md](../../templates/committee-report.md); the model is in [planning committee](../model/planning-committee.md).

## What to check

1. **Executive summary.** Could you stop here and know what is being built, the approach, and what it commits you to (token spend and your own review time)?
2. **Scope.** Are the out-of-scope items the ones most likely to be assumed in by mistake?
3. **Proposals and the vote.** Were competing approaches really argued? Were the voting seats from different lineages? Were votes and reasons **captured during deliberation**? A tidy rationale that reads as written afterward is a warning sign — check the transcript appendix for the live record.
4. **Losing proposals.** Are they stated in their strongest form, with the specific reason each lost? If a loser is stated as a straw man, send it back.
5. **Acceptance criteria.** Each criterion must be numbered, in EARS form ("When <trigger>, the system shall <observable response>"), and testable. Ask of each: how would the gate check this? Untestable criteria are rewritten until they are.
6. **Pattern check.** Does the plan follow the [app architecture pattern](../model/app-architecture-pattern.md)? Any deviation — especially API-first — must be named as an explicit decision, not left implicit. Does it conflict with a standard, or duplicate a capability the pattern already provides? A conflict should have become a standards-change proposal, not been absorbed.
7. **Execution plan.** Seat assignments sensible for the work type? Token budget and reporting cadence stated?
8. **Fast path or full?** Check the tier. Short-form reports (summary, voting record, plan, approval) are for small, low-risk, reversible work. Architectural or multi-step work needs the full report.
9. **Open questions and risks.** Anything undecided has a named decider and a date.

## Decisions

- **Approve as written.** The report is filed as is; the spec is filed as the living record; dispatch follows.
- **Approve as amended.** Say what to change. Amendments are folded into the filed copy so the repo holds the approved version, not a draft plus a chat message.
- **Reject.** Say why. The conductor takes the question back to the committee; the rejected report and its reasons stay on record so the question is not re-litigated blindly.

You may ask questions at any point; the conductor will take them back to the committee.

## Common reasons to send back

- Votes unanimous with no recorded dissent and no strong losing proposal.
- Acceptance criteria that describe activity rather than observable behavior.
- No mention of the pattern, or an unflagged deviation.
- Scope that grew between the summary and the plan.
