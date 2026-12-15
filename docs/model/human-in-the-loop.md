# Human in the loop

The factory is not unattended. A human is in the loop at the front (the owner approves the plan), in the middle (the owner reviews a closing packet at the gate), and at the end (a human answers for what ships). Everything between those points runs on rails and reports to the oversight board.

The owner is "fire-and-forget": the owner should never have to hold a follow-up in their head. The oversight processes — the work record (the pull request, its review verdict comments, and the queue state), the closing gate, standing reports — are the safety net that makes that safe.

## The front door

The conductor is the single interface between the owner and the factory: conductor and committee chair, not a worker seat. Work is dispatched to the fleet; the owner deals with the conductor. Every agent communication stays human-readable on the git host so the owner can monitor and interject at any point.

## Capture — nothing lives in a head

An idea that exists only in someone's memory is already lost; it just doesn't know it yet. Capture is a first-class step, ahead of intake:

- **Drop it where you stand.** The owner states the idea in the front-door chat, or any writer — human or agent — drops one markdown note per idea into a repo's inbox (`docs/inbox/`, named `YYYY-MM-DD-<slug>.md`). The note carries the idea in the words it arrived in and is never edited after the drop.
- **The conductor files it in the same pass.** Every capture becomes a filed work item in the record, with the original wording preserved — or a wiki page, when it is knowledge rather than work. The conductor confirms the filing back to the owner; from that moment the owner does not track it.
- **A filed item carries its lane from birth.** Fast path or full committee, set at filing — so a captured idea is already on the road to development, not sitting in a someday list.
- **The sweep is the safety net.** The standing ingest pass files inbox notes and moves them to `processed/`; anything that cannot be filed cleanly is reported as an exception, never silently dropped.

The owner's part ends at saying the idea once. The system's part is that it cannot fall out.

## The five touchpoints

The conductor interrupts the owner at exactly five points:

1. **A committee report is ready for review.** Planning output lands as a filed report; nothing dispatches until the owner approves it as written or amended.
2. **A spike needs approval.** Exploratory work that is not yet an approved plan asks first.
3. **A judgment call at a key decision point.** The decisions that are the owner's — scope, money, direction — are brought with the options worked out.
4. **A merge is ready, with its order.** See the merge queue below.
5. **The owner is holding up the work.** Anything waiting on the owner is flagged as their bottleneck, plainly, including in the daily status report.

Everything else runs without the owner.

## What never runs unattended

Regardless of automation, these stay with the owner:

- Dispatching committee-planned work before the owner approves its committee report.
- Destructive or irreversible production data operations.
- Credential or access changes.

Approvals surface in the front-door chat, in one place.

## The merge queue

The conductor owns the merge queue. A pull request is not clear until the conductor says **"merge now,"** and the call carries its place in the order. Merge order is set to deconflict work in flight: pull requests that touch the same ground merge in the order that avoids rework, and parallel work on the same files is serialized. When stacked pull requests share files, the practice is serial: rebase one onto main, merge it, then rebase the next onto the new main. The owner merges from the queue, never from the raw PR list.

## What the owner does not hear

Rework traffic: rebases, fix rounds, review rounds, thread completions. Silence means everyone is working on their respective tasks. If the owner is waiting on something and does not see it, they ask — the absence of a message is never a dropped thread; the pull request, its review verdict comments, and the queue state hold the record.

## Standing reports

- **Daily factory status** — open items, current priority, capacity, and the bottleneck list of items awaiting the owner's action.
- **Factory pulse** — every couple of hours while the factory is active, a small summary of what changed: merges, work in flight, anything waiting on the owner. Silent when nothing changed, and silent when the factory is idle. The factory does not report on non-things.

Times and cadences are the adopter's to set.

## Governance cadences

| Cadence | Who | Decides |
|---|---|---|
| Roadmap & intake review | Owner + conductor, committee input | What gets worked, in what order: quality, security, and committed functionality first; feature requests after |
| PR / release review | Owner + conductor | PRs approved for merge; production upgrades |
| Nightly docs & wiki sweep | Conductor (automatic) | Nothing material lands undocumented — see [continuous improvement](continuous-improvement.md) |
| Cost reporting | Conductor (automatic) | Cost aggregated from the harness ledgers and reported on a set cadence |
| Daily factory status | Conductor (automatic) | See standing reports above |
| Factory pulse | Conductor (automatic) | See standing reports above |

## The two piles

Work the factory could do collects in two piles, and the owner's throttle is the gate between them:

- **Needs to be done** — candidate work, filed and visible: unscored ideas, audit findings, someday items. Filing here is free and encouraged. Nothing in this pile is dispatched, and its size is not a backlog to feel guilty about — it is the factory's memory of what might matter.
- **Approved** — the work the owner has promoted. The fleet pulls from this pile alone.

The owner throttles the factory by what they promote, never by slowing work already in flight. The conductor keeps both piles visible in the standing reports, so every promotion decision is made against the whole picture.

## The attention budget

The owner's review time is budgeted like token spend. The needs-attention queue carries a **depth tripwire**: if the queue of items awaiting the owner (reports to approve, closing packets, escalations) exceeds a set depth, intake slows — fast-path routing tightens and new committee work pauses — rather than the owner's hours expanding to meet the queue. The depth and the weekly hours are the owner's to set.

A step that routinely needs the owner to re-join, re-approve, or re-authenticate is a design defect, not a procedure.

## Tempo

Tempo is a configurable posture: when agent work runs, and how human gates wait without stalling unrelated work. A fully hands-off posture — the factory runs around the clock, workers proceed at full access inside their isolated workspaces, and the closing gate is the apprehension point — is one end of the dial; the owner accepts that they may be the show-stopper at the human gates, which is why the touchpoints above exist: to make those gates few, brief, and well-prepared. A more conservative posture schedules work windows or supervises more of it. Whatever the posture, human gates wait without blocking unrelated work.

## Rules

- All agent communication is human-readable. The owner can monitor and interject at any point.
- Single front door. The owner manages the factory through the conductor; the stack underneath is for diving into by choice, never by necessity.
- The owner's laptop is a viewport, never a host.
- No recurring re-approvals.
- **Read back before reporting done.** Every filing, comment, and configuration change is read back from the record before the conductor reports it. A write that has not been read back has not happened yet.
- **Stalls escalate.** A gate that has not moved across two check cycles is a stall: the conductor escalates it in the next report, naming the block and the action that clears it. An unchanged gate is never reported as "no change."
- **Questions carry the as-built design.** A question put to the owner states what is already built — the current behavior — before it asks, so the owner decides between staying the course and changing it, with the facts in hand.
- **Approvals are explicit and item-scoped.** The conductor dispatches on a stated approval. Discussion and exploration produce filings and findings, not dispatches — and approving one item approves that item.
- Designed for small scale and a human of one. Scale problems — review bandwidth, factory tenancy and isolation — are deferred until they bind.
