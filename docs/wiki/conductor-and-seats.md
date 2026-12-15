# Conductor and seats

**Summary**: One conductor is the single front door and committee chair; seats are model × harness × effort configurations from distinct lineages, run by a control plane in isolated workspaces.

**Sources**: [The agent fleet](../model/agent-fleet.md), [the factory model overview](../model/overview.md).

**Last updated**: 2026-12-15

---

## Roles in the fleet

- **Conductor** — intake, committee chair, dispatch, reporting, approvals. Not a worker seat. Continuity lives in the repos, so losing it is a slowdown, not a single point of failure.
- **Edge** — an always-on listener for webhooks, schedules, and alerts. Hands events to the conductor or fires a deterministic workflow; never prompts workers directly.
- **Control plane** — runs every seat in its native harness: threads, worktrees, checkpoints, approvals, usage accounting. Supervised mode for the conductor's threads; auto-accept only inside isolated worktrees.
- **Deterministic layer** — typed, repeatable workflows with vaulted secrets and an audit trail.
- **Oversight board** — one intake shape per app, per-platform adapters, never a fabricated field.

## Seats

A seat is a configuration (model × harness × effort), drawn from at least two and ideally three lineages, each in its native harness. The conductor dispatches across those lineages by measured load and capability, not by a standing preference for one vendor. Committee seats plan and vote; worker seats execute approved specs. Configurations are scored by outcomes in [the work record](work-log.md).

Carry-over lessons: authenticate seats through each vendor's command-line login first; approval enforcement is per tool class, not per seat; check that each seat actually reports usage; a client-side permission cap is per-device unless the control plane enforces policy server-side.

## Trust boundaries

The host is reachable only over a private network. The fleet works as a machine account (push, never admin). Secrets live in vaults. Workers run in a fresh worktree per task with task-scoped credentials and provider keys outside the workspace. Per-task containers are an advanced, unproven option.

The conductor checks surface overlap and fleet load before dispatch and keeps the live roster to active workers. [Fleet scheduling](../model/agent-fleet.md#scheduling) defines how write-ahead work, verification, and rebases take their turns.

## Related pages

- [Planning committee](planning-committee.md)
- [Work record](work-log.md)
- [Human gates](human-gates.md)
- [Factory process](factory-process.md)
- [Glossary](glossary.md)
