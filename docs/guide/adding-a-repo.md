# Adding a repo

How to extend the fleet to a new repository. The model rules are in [agent fleet](../model/agent-fleet.md), [closing gate](../model/closing-gate.md), and [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md); the recipe stages that build the original setup are in the [recipe](../recipe/README.md).

## Checklist

1. **Create the repo on the git host** inside the organization that already holds the factory's repos.
2. **Grant the machine account access.** Push, never admin. The fleet works as the machine account, never as your personal account.
3. **Turn on secret scanning and push protection** for the repo before anything else lands.
4. **Scaffold the knowledge layer.** Add `docs/raw/`, `docs/wiki/` (with `index.md` and `log.md`), `docs/inbox/` (with `processed/`), `docs/schema/`, and the front door `docs/index.md`. Copy the schema from [../schema/](../schema/README.md). A very small repo may run the flat form, described there, and graduate later.
5. **Add the agent entry file.** Create the root `AGENTS.md` from [templates/agents-md-snippet.md](../../templates/agents-md-snippet.md), including the binding paragraph for the standards, ahead of the pointer to `docs/index.md`.
6. **Add the work-item template** from [templates/work-item.md](../../templates/work-item.md) so every item has outcome, scope, criteria, lane, and an execution record.
7. **Add CI.** Start from [templates/ci-gate/github-actions-django-ci.yml](../../templates/ci-gate/github-actions-django-ci.yml) for a Django app, and add the security-station jobs (static analysis, dependency audit, secret scan).
8. **Define the gate** in the versioned gate definition, then mirror it into the ruleset on `main`: pull request required, required checks green, approval required, no force pushes.
9. **Use the bare check-run name** for each required check in the ruleset. A workflow with a display name prints checks as `CI / tests`; the ruleset context must be the check run's own name, `tests`. If you copy the printed form, the requirement stays pending forever. Name jobs with stable ids and say so in the workflow's header comment.
10. **Derive the app from the reference implementation**, if it is an application: choose the module list, and record the **pattern version** you derived from. See [app architecture pattern](../model/app-architecture-pattern.md).
11. **Enroll the repo with the conductor** so intake, the nightly sweep, and the oversight board include it. Add an adapter for any platform the board cannot yet read, and leave unreportable fields empty.
12. **Run one small item end to end** through the full gate before trusting the repo with real work.

## Done when

A machine-account pull request in the new repo is blocked from merging until the required checks are green and an approval is on record; the wiki front door resolves every collection; and the first item's record is its pull request, the review verdict comments on it, and its place in the queue — not a session log.

## Pitfalls

- Skipping the binding paragraph in the entry file: agents will not know the standards bind them.
- Copying required-check names from the printed checks list.
- Giving the machine account admin "just for setup" and never taking it back.
- Docs living outside the tree: every collection must be linked from `docs/index.md`.
