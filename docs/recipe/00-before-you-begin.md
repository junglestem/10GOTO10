# Stage 0 — Before you begin

**Label: baseline.**

## What you are building

Not infrastructure yet — a set of decisions, written down. The factory's later stages are mostly mechanical once these are made, and painful to redo if they were made implicitly. The output is a **one-page charter** that you commit as the first document in your record.

## Decisions to make

1. **Who is the owner, and what is their review budget?** The owner approves plans, reviews closing packets, and answers for what ships. Their attention is the scarcest input (see [human in the loop](../model/human-in-the-loop.md)). Decide how many hours a week they can give, and therefore how deep the needs-attention queue may get before intake slows.
2. **Which model lineages will you use?** Use at least two, ideally three, distinct model vendors. Lineage separation is what makes committee disagreement and peer review worth having: a single lineage reviewing its own work shares its blind spots. Check that each vendor offers an agent harness you can run under your control plane, and a command-line login.
3. **Where will the fleet run?** You need an always-on host (a small server, a spare machine, or a cloud instance) that can stay up without anyone's laptop. Decide its size and where it lives. See [stage 2](02-the-host.md).
4. **Where will your apps deploy?** The factory ships to a production platform per app. Choose it, or defer the choice until stage 11; just record that it is open.
5. **What is the machine account called?** The fleet works as its own identity on the git host, with push access and never admin. Pick the name now.
6. **What is the leak and secret policy?** Decide what must never appear in a repo: credentials, customer data, hostnames you want private. Decide who scans, with what, and what blocks a push.
7. **Which git host?** The examples in this recipe assume a GitHub-compatible host — pull requests, rulesets on a main branch, and workflow files for CI. Any host with equivalents works; where this recipe says "the git host", read it that way.
8. **What is your posture on tempo?** Decide whether the fleet runs around the clock or in windows (see tempo in [human in the loop](../model/human-in-the-loop.md)).

## The one-page charter

Write it as a single markdown file in your first repo, no longer than a page. An outline:

```markdown
# Factory charter

## Owner and attention budget
- Owner: <role/person>
- Weekly review hours: <n>
- Needs-attention queue depth tripwire: <n items>

## Lineages
- A: <vendor / harness>
- B: <vendor / harness>
- C: <vendor / harness, optional>

## Where things run
- Fleet host: <where>, private network only
- Production platform(s): <list or "open">
- Git host: <which>
- Machine account: <name> (push, never admin)

## Policies
- Secrets: never in repos; vault location: <where>
- Secret scanning and push protection: <what>
- Human gates that never run unattended: plan approval,
  destructive production data operations, credential or access changes

## Tempo
- <around the clock | windows>

## Open questions
- <anything undecided, with who decides and by when>
```

## Pitfalls

- **A single lineage.** It is tempting to run everything on one vendor's seats. You will lose the independent review that the committee and peer review depend on.
- **No owner budget.** If the owner's time is not written down, the queue will grow until the owner becomes the bottleneck.
- **Leaving the machine account for later.** Work done as a personal account is attributed to the wrong identity and can reach beyond what you intended.

**Done when** the charter is written, committed, and the owner has read it and agreed that its decisions — lineages, host, machine account name, review budget, and secret policy — are the ones they want to build on.

Next: [Stage 1 — The record](01-the-record.md)
