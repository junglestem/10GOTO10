# Troubleshooting

Symptom, cause, fix. For the model behind each item, follow the links.

## A required check stays pending although the job is green

- **Cause.** The ruleset's required context was copied from the printed checks list (`CI / tests`) instead of the check run's own name (`tests`).
- **Fix.** Edit the ruleset to use the bare check-run name, character for character. Put the bare names in the gate definition. See [closing gate](../model/closing-gate.md).

## A seat's thread is stalled

- **Cause.** Usually a pending approval. Approval enforcement is per tool class, not per seat: shell commands and writes ask; native reads do not. Some seats trigger many more approvals for the same task.
- **Fix.** Answer the approval in the client (approvals are never answered by agents). If one seat constantly stalls, count it as a human-touches problem and re-evaluate its mode or configuration — auto-accept only inside isolated worktrees. See [agent fleet](../model/agent-fleet.md).

## A thread died with work still open

- **Cause.** The agent crashed or was stopped before the pull request was finished or reviewed.
- **Fix.** The conductor records that on the pull request or in the queue. Nobody files a work log, and a reviewer does not push a closing commit onto the branch. See [the work record](../model/work-log-and-attribution.md).

## A pull request does not show which seat did the work

- **Cause.** Authorship does not identify the seat, or a review comment does not name the seat that wrote it.
- **Fix.** Attribution is pull-request authorship and review comments. This is a process exception, surfaced on the oversight board. Do not open a session file to paper over it. Unattributed work must not be silently absorbed.

## A PR hit the send-back cap

- **Cause.** Three rounds failed at the gate; the item escalated to you.
- **Fix.** Read the loop history. Decide whether the spec, the acceptance criteria, the seat configuration, or the task size is the problem, and return the item to planning if needed. Do not simply approve a fourth round. See [reviewing a closing packet](reviewing-a-closing-packet.md).

## The needs-attention queue tripped the depth tripwire

- **Cause.** More items await you than the depth you set.
- **Fix.** Clear the oldest bottleneck items first. Intake is already slowing by design. If it trips repeatedly, either raise the depth, give the factory more of your hours, or shrink what reaches you: tighten routing so fewer items need a full report. See [daily operation](daily-operation.md).

## Wiki lint reports findings

- **Cause.** Mechanical findings (broken links, orphan pages, index drift, format) come from a script; judgment findings (contradictions, stale claims) come from the conductor.
- **Fix.** Mechanical ones are fixed by the next ingest pass. Judgment findings arrive as a numbered list with suggested fixes; decide the exceptions, and the wiki is never blocked on them. See [wiki schema](../schema/wiki-schema.md).

## Cost shows a seat as blind or zero

- **Cause.** Some seat integrations do not report usage or model into the control plane, so the usage view is empty for that seat.
- **Fix.** Check per seat that usage is recorded before relying on the ledger for it. Where it is not, read the seat's own session ledger directly. Never fill the gap with self-reported figures. See [the work record](../model/work-log-and-attribution.md).

## Documentation and the reference implementation disagree

- **Cause.** One of them drifted.
- **Fix.** This is a defect. Work that touches the disagreement stops and escalates to you; neither side wins by default. Decide which is right, then have the losing side fixed. See [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).

## Someone is looking for a session ETA

- **Cause.** Progress ETAs used to live in work-log updates. Seats no longer file those.
- **Fix.** Readiness and blockers are the queue state and the pull request. Do not open a session file to hold an ETA. If the thread is dead, see above. See [the work record](../model/work-log-and-attribution.md).

## A worker says a standard blocks the task

- **Cause.** Either a real conflict or a needed deviation.
- **Fix.** That is a stop-and-escalate by design. Workers never grant exceptions. Decide: approve a scoped, expiring exception, or turn it into a standards-change proposal.


### A check queues forever while runners sit idle

**Cause:** the job is pinned to runner labels that no available runner carries. The queue is honest; the job is waiting for a machine that does not exist, and it looks exactly like a hang.

**Fix:** compare the job's required labels with the labels the fleet's runners actually carry, and align them. When several checks appear stuck, rule this out before suspecting the code.
