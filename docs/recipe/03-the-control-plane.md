# Stage 3 — The control plane

**Label: baseline** (worker isolation by worktree). Per-task container isolation is **advanced** — see the end of this page.

## What you are building

The control plane is the program that runs your seats. It conducts each seat in its own native harness, gives you threads, isolated worktrees, per-turn checkpoints, approvals, usage accounting, and one view across hosts (see [agent fleet](../model/agent-fleet.md)). In this stage you install it on the fleet host and connect one seat per lineage.

## Steps

1. **Install the control plane** on the fleet host as a service under the service user from [stage 2](02-the-host.md). Keep its state directory under that user. Disable telemetry you do not want.
2. **Reach it over the private network only.** Terminate TLS at a private-network proxy if the control-plane client needs HTTPS. Confirm it is not publicly reachable.
3. **Connect each seat through its vendor's own command-line login.** Log in to each vendor's CLI on the host, then point the control plane at that existing login.
4. **Set approval modes** (see below).
5. **Give the control plane git access as the machine account**, not as a personal account. Worktree mode needs git remote authentication as the service user: a credential helper and a login for the machine account. Verify by creating a worktree.
6. **Run a read-only smoke thread per seat.** Ask each seat to summarize a small repo, with approvals required. Then check the working tree is untouched.
7. **Add the control-plane client** on the owner's machine and phone as a viewport.

## Approval modes

- **Supervised** — the seat asks before shell commands and file writes. Use it for the conductor's threads and for any seat not in an isolated workspace.
- **Auto-accept edits** — the seat edits without asking. Use it **only in isolated worktrees** whose credentials are task-scoped. This is how worker seats avoid making the owner a per-thread approval bottleneck.

## Lessons that carry across control planes

- **Authenticate through the vendor CLI first.** In-app browser sign-in flows commonly fail: they dead-end at a plan-upgrade page, or redirect to a localhost callback on the wrong machine. The CLI login, performed on the host, worked every time.
- **Enforcement is per tool class, not per seat.** Shell commands and file writes ask for approval; native read tools often do not. A seat that reads files through the shell will trigger more approvals than one using a native read tool for the same job. Expect seats to differ; **human touches per task** is a real per-seat metric to track.
- **A permission cap set in the client is per-device.** Unless the control plane has a server-side policy, an approval cap configured in one client is not enforced by the server for other clients or agent connections. Find out where your cap actually lives, and verify it by trying to exceed it.
- **Approvals stay client-side.** The conductor's agent connection can answer a seat's *questions* but typically cannot approve a *permission request* — that is by design. Plan for the owner to approve from a client.
- **Not every seat integration is equal.** Some integrations report token usage per turn; some report none, leaving the usage page blind to that seat. Some expose checkpoint restore; some do not. Check usage reporting **per seat** before you rely on the control plane's accounting, and note that checkpoints are ordinary git refs you can reset to by hand if a restore control is missing.
- **Agent-connection credentials are scoped and expire.** The conductor's connection to the control plane is a granted credential with a scope and a lifetime; record when it expires and how it is renewed. A hosted connector that cannot reach your private network will not onboard it; a manual authorization flow may be needed.
- **Always set the workspace after choosing the project**, and check the footer says what you intended. A worktree choice made too early may silently fall back to the current checkout.

## Decisions to make

- Which approval mode each thread type gets.
- Where usage is recorded and which seats need a separate ledger source.
- How long the conductor's credential lasts and who renews it.
- Keep one register of everything that expires — credentials, secrets, certificates — each entry with its renewal owner and a reminder set *before* the date. The factory surfaces an expiry before it bites, never after.

## Pitfalls

- **Auto-accept outside an isolated worktree.** A seat with free edit rights on a shared checkout can damage it.
- **Trusting a client-side cap as a control.**
- **Assuming the cost ledger covers every seat.**

## Advanced — per-task containers

*Advanced: specified, not yet proven in operation.* Worktree isolation is the baseline: a fresh workspace per task, task-scoped credentials, provider keys outside the workspace. A container per task would harden the same boundary, and a lighter on-host sandbox may be an intermediate tier. Do not build either until your [work record](../model/work-log-and-attribution.md) shows worktree isolation is not enough.

**Done when** every seat completes a read-only task, the working tree is unchanged afterward, each seat's approvals behave as you configured (a write is asked for, an auto-accept worktree thread edits without asking), and a worktree can be created as the machine account.

Next: [Stage 4 — The seats and the committee](04-the-seats-and-the-committee.md)
