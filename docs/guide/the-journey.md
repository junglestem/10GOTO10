# The journey — from idea to shipped

How one piece of work travels the factory, end to end, written for the owner bringing the factory a new idea. The [factory process](../wiki/factory-process.md) draws the line; this page walks it. The recipe's [first end-to-end run](../recipe/11-the-first-end-to-end-run.md) is the same journey performed once, deliberately, to prove a new factory works.

## 1. The idea

Say it once, where you stand — in the front-door chat, or as a note dropped in a repo's [inbox](../inbox/README.md). The conductor files it as a work item in your words and confirms the filing; from that moment it cannot get lost, and you do not track it. (See [capture](../model/human-in-the-loop.md#capture--nothing-lives-in-a-head).) An idea that stays in your head is the only kind this factory can lose.

## 2. Fleshing it out

Most ideas are not ready to be scoped yet, and the factory does not pretend otherwise. Before anything is planned:

- **Talk it through with the conductor.** What problem, whose, what "done" looks like, what it must not break. The conductor checks the wiki and the pattern library for prior art — the factory may have already solved this, or deliberately rejected it, and the record says which.
- **Test concepts cheaply.** Where the idea turns on an unknown — a library, an integration, a design — run a **spike**: a small, time-boxed exploration whose deliverable is a finding, not code to keep. Spikes ask the owner's approval first (they are one of the [five touchpoints](../model/human-in-the-loop.md#the-five-touchpoints)).
- **Try more than one shape.** Competing concepts are sketched or spiked in the open, and the losers are recorded with their reasons. An idea that survives contact with an alternative is a stronger scope than one that never met one.

Fleshing out ends when the idea can be stated as an outcome with edges — or when it is honestly dead, which is also a finding worth filing.

## 3. The scope

The survivor becomes a project scope: a filed [work item](../../templates/work-item.md) carrying the outcome, the context, what is in scope and what is explicitly out, acceptance criteria a stranger could check, and dependencies. The conductor routes it and records the lane on the item:

- **Fast path** — small, well-understood, inside existing patterns: straight to a worker seat.
- **Full committee** — anything with real design choices, a new pattern, or a deviation from one.

## 4. The committee

On the full-committee lane, three or four seats from distinct lineages take the scope and argue competing approaches, checking each against the standards and the existing capability inventory first — a conflict with a standard converts to a standards-change proposal, never a quiet exception. They vote, and the [committee report](../../templates/committee-report.md) records the winning approach, the execution spec, and the losing proposals in their strongest form. The conductor surfaces it; **nothing is built until the owner approves it**, as written or as amended. (See [reviewing a committee report](reviewing-a-committee-report.md).)

## 5. Implementation

Worker seats build the approved spec — each in an isolated worktree, opening pull requests against the spec. No seat files a work log. The pull request is the record of the work. The budget sits in the planning, so execution is deliberately the most mechanical step: build what was approved, file questions back through the conductor when the spec runs out, and never improvise a design decision the committee did not make.

## 6. The gate

Every pull request passes [the closing gate](../model/closing-gate.md) in order — security checks, the automated review bot's first pass, holdout verification, peer review, the owner's review of the [closing packet](reviewing-a-closing-packet.md), the review bot's final pass, merge. Peer review is a full-strength station, never an optimization target. A failure at any station sends the work back to build, never forward. The conductor calls "merge now" with the PR's place in the order, and only when its checks have cleared. When stacked pull requests share files, the order is serial: rebase one, merge it, then rebase the next onto the new main.

## 7. Ship, observe, learn

Merged work deploys, and production reports back: the owner confirms the item behaves as its acceptance criteria said it would. Then the loop closes — lessons from the run are filed as inbox notes and land in the wiki and the pattern library, so the next idea starts from everything this one taught. That compounding is the point of the factory: the journey is the same every time, and the factory walking it is smarter every time.

## The owner's part, in one view

Capture the idea · approve spikes · approve the committee report · merge at the gate · confirm it works in production. Everything else is the factory's.
