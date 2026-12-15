# Stage 8 — The work record

**Label: baseline** (proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

The record of who did what, without a work log. No seat files one. The pull request, its review verdict comments, and the queue state are the record. Attribution is pull-request authorship and review comments. The model is in [the work record and attribution](../model/work-log-and-attribution.md); this stage makes it real.

## Steps

1. **Make the pull request the record of the work.** The seat that does the work opens the pull request, so authorship is the attribution. Do not add a `Session:` line, and do not create `docs/worklog/`.
2. **Deliver review verdicts as comments.** A reviewer comments on the pull request and names the head it reviewed. Put this in the conductor's rules and in the agent entry rules ([../../templates/agents-md-snippet.md](../../templates/agents-md-snippet.md)).
3. **Forbid reviewer pushes.** A review seat never pushes commits to the branch it is reviewing. A push moves the head and invalidates the verdict. A fix goes back to the authoring seat.
4. **Keep queue state as part of the record.** The conductor's merge queue is where readiness and merge order live. A pull request is not clear until the queue says so.
5. **Do not ask seats to self-report tokens or cost.** Where you keep cost figures, they come from each harness's own ledger. A seat does not type them into a file.

## Decisions

- How a verdict comment names the head it reviewed, so a later reader can see which commit the verdict covers.

## Pitfalls

- A reviewer pushing a fix onto the branch. That move invalidates the verdict.
- Filing a session log out of habit. There is nothing to sign.
- Treating a missing chat message as missing state. The pull request, the verdict comments, and the queue hold the record.
- Asking a seat to estimate its own cost.

**Done when** a pull request's author is the seat that did the work, each review verdict is a comment naming the head it covers, no commit on the branch was pushed by the reviewer, and the queue shows whether the pull request is clear to merge.

Next: [Stage 9 — The closing gate](09-the-closing-gate.md).
