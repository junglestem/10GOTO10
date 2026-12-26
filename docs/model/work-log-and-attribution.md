# The work record and attribution

How the factory knows who did what. Seats do not file work logs. That practice stopped by owner ruling on 2026-12-13. The record of a piece of work is the pull request, the review verdict comments on it, and the queue state.

## The record

Three things, together, are the record:

- **The pull request.** Authorship, the change, and the discussion. The author is the seat that did the work.
- **Review verdict comments.** A reviewer delivers a verdict as a comment on the pull request and names the head it reviewed. A reviewer never pushes commits to that branch. A push moves the head. A verdict and a green check are evidence about one exact head, so the push invalidates them.
- **The queue state.** The conductor's merge queue holds readiness and order. What is clear to merge is read from the queue, not reconstructed from memory.

Token and cost figures are not part of this record, and a seat never self-reports them. Where the factory keeps them, they come from each harness's own ledger.

## Attribution

- Contributions credit the seat that authored the pull request, and the seat that wrote each review comment.
- A review comment names the reviewing seat and the head it reviewed. That comment is the verdict.
- A pull request from the fleet whose authorship does not show which seat did the work is unattributed work: a process exception, surfaced on the oversight board, not silently absorbed.

## Rules

- **No seat files a work log.**
- **Reviewers comment. They do not push** to the branch under review.
- **The queue state is part of the record.**
- **Read the record back** before reporting that a verdict or a queue move happened.
