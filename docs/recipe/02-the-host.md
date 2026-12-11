# Stage 2 — The host

**Label: baseline.**

## What you are building

The always-on fleet host: the machine the control plane, the edge, and the deterministic layer run on. The principle (from the model's [trust boundaries](../model/overview.md#trust-boundaries--the-load-bearing-walls)) is that the host is reachable **only over a private network** and nothing on it is public. The owner's own machines are **viewports, never hosts** — the factory runs whether or not the owner's laptop is awake.

## Steps

1. **Provision the host.** A machine that stays up: a small server, a virtual machine, or a cloud instance. Install a current long-term-support operating system and apply updates.
2. **Create a service user** for the fleet, separate from any personal account. Services run as this user.
3. **Put the host on a private network** (a mesh VPN or an equivalent private overlay). The reference choice is **Tailscale**, a WireGuard-based mesh VPN: enroll the host, enroll the owner's machines as clients, and reach every service at its mesh address. A self-hosted Headscale control server, hand-rolled WireGuard, ZeroTier, or NetBird satisfies the same requirement — what the model depends on is the properties (a private overlay, no public inbound surface, per-device identity), not the vendor. The owner's machines join the same network as clients. Close every public inbound port at the host firewall. If a later stage needs public webhook ingress, add it deliberately at that stage and keep it narrow.
4. **Bind services to localhost and the private-network address only.** Check with a port scan from outside the private network that nothing answers.
5. **Make services start on boot**, unattended, under the service manager. Order them so that anything depending on the private network waits for it.
6. **Back up the host and test a restore.** Take backups both locally and offsite. Decide what the backup must contain (service state, configuration, the vault's encrypted store — never plaintext secrets in a place the backup cannot protect). Then perform a real restore to a scratch location and confirm it works. A backup you have not restored is a hope, not a backup.
7. **Record the host's setup** in a short note in your record, with no credentials in it: what runs, where state lives, how to rebuild.

## Decisions to make

- Where the host lives and who can physically reach it.
- The backup cadence and where the offsite copy goes.
- Whether to add a second host later. Design for it — keep per-host configuration separate — but build one first.

## Pitfalls

- **A public port "just for now".** It stays. Use the private network from day one.
- **Treating the owner's laptop as part of the factory.** If anything essential only runs there, the factory stops when the laptop closes.
- **Backups that were never restored.**
- **Boot-order surprises.** A service that binds to the private-network address fails if it starts before the network is up. Test a cold boot.

**Done when** a reboot brings the host back unattended — all fleet services running, reachable over the private network, and nothing reachable publicly — and a restore from backup has been performed successfully at least once.

Next: [Stage 3 — The control plane](03-the-control-plane.md)
