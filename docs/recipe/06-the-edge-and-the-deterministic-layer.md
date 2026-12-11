# Stage 6 — The edge and the deterministic layer

**Label: baseline.**

## What you are building

Two layers that carry the factory's machinery without model calls:

- **The edge** — an always-on listener for webhooks, schedules, and alerts. It hands events to the conductor or fires a deterministic workflow, and **never prompts workers directly**.
- **The deterministic layer** — typed, repeatable workflows built once (by an agent) and then run at little or no model cost, with vaulted secrets and an audit trail. Application workflows belong to the application, not to this layer.

Together they let the factory automate "relatively unstructured cognitive work between the deterministic stages": the stages are machinery, and agents fill the gaps (see the [model overview](../model/overview.md)).

## Steps

1. **Install an event listener** on the fleet host. It receives events from the git host (issue opened, check failed), from schedulers, and from monitoring. Keep it bound to the private network; wire public webhook ingress only when you deliberately add event-driven dispatch, and keep that ingress narrow and authenticated.
2. **Install a deterministic-workflow tool** that supports typed, repeatable steps, a secrets vault, and an audit trail.
3. **Put secrets in the vault.** Provider keys, machine-account tokens, and webhook secrets all live there, not in repos or workflow definitions.
4. **Write one behavior: a test runner.** It checks out a repo, runs the test suite, and returns pass or fail with the output. Have an agent write it once and then review it.
5. **Wire one event to it.** For example, a "check failed" event fires the test-runner behavior to reproduce the failure and attach the output (the start of a diagnostics bundle).
6. **Define the handoff rule** between the edge and the conductor: which events fire a workflow directly, and which go to the conductor for routing.

## Decisions to make

- Which tools fill the two roles. Prefer a pair you can run on your own host and that has a vault.
- Which events are deterministic from day one (reproduce a failing test) and which always need the conductor (a new feature request).
- How you will record deterministic runs so the [deterministic share](../model/continuous-improvement.md) can be measured.

## Pitfalls

- **Edge prompts a worker directly.** That bypasses intake, planning, and approval. The edge only hands off.
- **Secrets in workflow files.**
- **Public ingress with no authentication.** Verify signatures on every incoming webhook.
- **A behavior no one reviewed.** It runs unattended; read it once.

**Done when** an **event triggers a behavior with no model call** — a failed-check or manual event runs the test runner on the host, the output is stored, and the audit trail shows the run.

Next: [Stage 7 — The knowledge layer](07-the-knowledge-layer.md)
