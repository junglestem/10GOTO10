# Stage 11 — The first end-to-end run

**Label: baseline** (proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

Evidence. Until one small real item has traveled the whole line, the factory is a collection of parts. Pick work that is real but low-stakes — a small user-visible improvement, not a rewrite — and take it through every stage. Use the [overview](../model/overview.md) as the map.

## Steps

1. **Intake.** File the item with [../../templates/work-item.md](../../templates/work-item.md): outcome, context, scope in and out, acceptance criteria, dependencies, lane.
2. **Routing.** The conductor classifies it fast path or full committee and records the outcome on the item. For this first run, choose the **full committee path** even if the item is small, so you exercise the committee.
3. **Committee.** Three or four seats from different lineages plan, argue competing approaches, and vote; votes and reasons are captured as they are cast. The report follows [../../templates/committee-report.md](../../templates/committee-report.md), with losing proposals recorded in their strongest form.
4. **Approval.** The conductor surfaces the report in the front-door chat. The owner approves as written or as amended; amendments are folded into the filed copy. Nothing dispatches before this.
5. **Execution.** A worker seat builds the approved spec in an isolated worktree with dev-loop tests and opens a pull request. It does not file a work log. The pull request is the record of the work.
6. **The full gate.** Run every station in order (see [stage 9](09-the-closing-gate.md)), including a seat-assembled closing packet. Allow at least one honest send-back if the review finds one; do not manufacture a clean run.
7. **Merge.** The owner approves from the merge queue, and the conductor says "merge now."
8. **Deploy.** The merge deploys through whatever platform path the app uses — on the reference platform (Render), an auto-deploy of the app's services. **Verify the deploy actually fired** and reached live: an auto-deploy that silently does not happen is a known failure shape, and its first symptom is production quietly running yesterday's merge. Trigger it manually and note the miss.
9. **Observe.** Production reports back to the oversight board: deploy state, health, backup status. Confirm the item behaves as its acceptance criteria say.
10. **Close out.** The conductor checks the record: the merged pull request, its review verdict comments, and the queue. No seat signs out of a work log. File what was learned in the lessons file and drop an inbox note for the wiki ingest.

## Decisions

- Which item. Pick something the owner can verify in under a minute in production.
- Whether to also run a fast-path item afterwards, to compare effort per change.

## Pitfalls

- Skipping stages because the item is small. Every skipped stage is a stage you have not proven.
- Letting the owner relay messages by hand between seats; the point is that the rails carry it.
- Treating the first send-back as a failure. It is normal traffic, up to the cap.
- Leaving lessons in someone's head.

**Done when** the item is live in production, the merged pull request and its review verdict comments are the record of the work (no work-log session), and its lessons are filed in the lessons file with an inbox note ready for ingest.

Next: [Stage 12 — Run it](12-run-it.md).
