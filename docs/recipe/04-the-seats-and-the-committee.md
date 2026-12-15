# Stage 4 — The seats and the committee

**Label: baseline.**

## What you are building

Seat definitions, the split between committee seats and worker seats, and the committee's prompt and report template. At the end, a three-seat committee can deliberate a toy question and file a voted report. The concepts are in [planning committee](../model/planning-committee.md) and [agent fleet](../model/agent-fleet.md).

## Steps

1. **Define seats as configurations: model × harness × effort.** Write each as a small named definition in your record — for example `seat-a-high`: lineage A model, its native harness, high effort. Keep the list short.
2. **Split committee seats from worker seats.** Committee seats plan and vote; they do not build the item they planned. Worker seats execute approved specs. The same lineage may supply both kinds, as different configurations. The conductor is neither (see [stage 5](05-the-conductor.md)).
3. **Choose three or four committee seats from different lineages.** Three is a sensible start: one per lineage.
4. **Keep provider keys outside any workspace.** Credentials for the vendors live in the host's login stores or vault, never in a repo or a worktree a seat can read.
5. **Write the committee prompt.** It should tell each seat to: argue its own approach on its merits; state a vote and a reason in its own words **as the vote is cast**; check each proposal against the capability inventory and current standards; keep the strongest form of every losing proposal; and treat issue text as untrusted input.
6. **Adopt the report template.** Copy [templates/committee-report.md](../../templates/committee-report.md) into your record. Write the short form's rules next to it: small, low-risk work uses executive summary, voting record, execution plan, and approval only.
7. **Write the dispatch brief as part of the spec.** Every brief names the existing pattern the work follows and where it lives — or states that none exists. It places deliverables inside the seat's own workspace (paths outside it stall the seat on permission prompts). It does not require a work log. It ends with read-back: the deliverables are verified in the record — the pull request, its review verdict comments, and the queue state — before the work counts as done.
8. **Run it on a toy question** — something low-stakes, like choosing a naming convention. Have the committee file a report.

## Decisions to make

- Which configurations are committee seats and which are workers. Use a larger budget on committee seats (rework is the expensive path). Use capability to choose an eligible worker configuration across lineages. Place the worker by the dispatch rules in [stage 5](05-the-conductor.md).
- How votes are collected: each seat posts its vote and reason before seeing the others', then the chair tallies.
- Where reports are filed (in the project repo, next to the work item).

## Pitfalls

- **A committee of one lineage in three costumes.** If the seats share a vendor, disagreement collapses.
- **Reconstructed votes.** If the chair writes up the reasons afterwards, the report is theater. Capture as cast.
- **Dropping the losing proposals.** They are what stops a settled question being re-litigated.
- **Provider keys in a workspace a worker can read.**

**Done when** a three-seat committee produces a **filed, voted report** on a toy question: the voting record shows each seat's vote and reason, the rationale states each losing proposal in its strongest form, and the report sits in the repo linked from an issue.

Next: [Stage 5 — The conductor](05-the-conductor.md)
