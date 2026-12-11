# Stage 1 — The record

**Label: baseline.**

## What you are building

The record is the git host: an organization, the first repository, a machine account, and the rules that make `main` safe. The record is the coordination surface and the single source of truth — issues and pull requests are where all agent communication lives, in human-readable form (see the [model overview](../model/overview.md)).

## Steps

1. **Create the organization and the first repo** — the repo that will hold the charter and, later, the gate definition and the factory's own docs.
2. **Create the machine account.** Use the name you chose in stage 0. Give it a repository role with **push but never admin**: it can open branches and pull requests, and it cannot change settings, rulesets, or secrets. It is a collaborator, never an owner.
3. **Turn on secret scanning and push protection** for the organization, so a commit containing a credential is blocked at push. Add a pre-commit or CI secrets scan as a required check later, at [stage 9](09-the-closing-gate.md).
4. **Add the work-item template.** Copy [templates/work-item.md](../../templates/work-item.md) into the repo's issue-template folder. It gives every item an outcome, scope in and out, acceptance criteria, dependencies, a lane (fast path or full committee), and an execution record.
5. **Add a ruleset on `main`** with the skeleton:
   - a pull request is required to change `main`;
   - at least one approving review is required;
   - force pushes are blocked, and deletion is blocked;
   - required status checks are **empty for now** — you add them in stage 9, once CI exists.
6. **Set up a `.gitignore`** that excludes credential-shaped files (keys, env files) and local databases.

## Decisions to make

- Whether the organization's own admin accounts are reserved for the owner only. They should be.
- Whether to require the owner as the approver, or allow a role-based approver group. At the start, require the owner.

## Pitfalls

- **Admin on the machine account.** An agent with admin can lift its own restrictions. Push access is enough for everything the fleet does.
- **A ruleset with no approval requirement.** The machine account could merge its own pull requests. Keep the approval rule on from the start.
- **Adding required checks before the checks exist.** A required check with no job behind it blocks every merge. Leave the list empty until stage 9.
- **Secrets in early commits.** History is permanent. Turn on push protection before the first real commit.

**Done when** the machine account can open a pull request against `main` and the pull request **cannot be merged without an approval** — and a test commit containing a fake credential-shaped string is blocked at push by push protection.

Next: [Stage 2 — The host](02-the-host.md)
