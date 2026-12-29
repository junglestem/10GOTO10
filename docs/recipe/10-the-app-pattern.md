# Stage 10 — The app pattern

**Label: baseline** (proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

A first application scaffolded on the factory's standing shape, with the pattern enforced by machinery. This stage builds the reference pattern; an adopter whose factory runs a different stack substitutes their own pattern here — what is not optional is that the pattern is declared and its seams are encoded as checks. The shape is described in [the app architecture pattern](../model/app-architecture-pattern.md): a modular monolith, HTMX-first, on the reference stack of Django + HTMX + Alpine + Tailwind + Huey. This stage is where the model's claim that "a standard enforced by noticing decays; a linted one does not" becomes testable.

## Steps

1. **Scaffold the project** with three small modules, for instance `catalog`, `orders`, and `notifications`, as in the invented example in the pattern document. Each module is a Django app with its own models, views, and a `services.py`.
2. **Put business operations in services.** Views call services; cross-module work goes service to service. Write one cross-module call, such as an order placement that reads a price from the catalog module's service.
3. **Compose by installed modules.** Verify that a module is present exactly when it is listed in `INSTALLED_APPS` with its URL include wired. No settings flags or runtime toggles for module presence.
4. **Generate the UI on the server.** Templates plus HTMX partials, light Alpine behavior, Tailwind for styling, no single-page app and no separate frontend build. Move a slow task onto the Huey queue.
5. **Add import contracts.** Encode the seam as rules a tool can check: views may not import other modules' views, and modules reach each other only through services. Run the contract check in CI as a required check.
6. **Add the API-consumer check.** A CI check that fails any new API route that does not declare its named consumer. If the app has no non-browser consumer, it has no API routes.
7. **Record the pattern version.** Note in the app's docs which pattern version it derives from (see [pattern reuse and deviation](../model/pattern-reuse-and-deviation.md)).
8. **Add both checks to the gate definition** and the ruleset (using bare check-run names; see [stage 9](09-the-closing-gate.md)).

9. **Measure the UI.** Apply the [design plumb line](../model/pattern-reuse-and-deviation.md#design-plumb-line) to the scaffold’s first UI change. Name the applicable standards in the brief and record the measurements in the UI review verdict.

## Decisions

- Whether this first app becomes the **reference implementation** other apps derive from. If so, keep it small, tested, and demonstrating every standard.
- Whether you keep the reference stack or substitute your own. The rules carry over; the specifics are yours to re-derive.

## Pitfalls

- An API endpoint per model "just in case". Add one only for a named consumer.
- A module hidden behind a feature flag. An unused module is absent, not disabled.
- Enforcing the seam by code review. Reviewers notice less as agent volume grows; the contract check does not.

**Done when** a deliberate view-to-view import between two modules fails CI on the contract check, and a new API route with no declared consumer fails the route check. The first UI review verdict records what it measured against the brief’s named standards.

Next: [Stage 11 — The first end-to-end run](11-the-first-end-to-end-run.md).
