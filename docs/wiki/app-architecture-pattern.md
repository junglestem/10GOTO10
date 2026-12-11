# App architecture pattern

**Summary**: One app pattern — not the only one. Apps are modular monoliths, HTMX-first, on a reference stack of Django + HTMX + Alpine + Tailwind + Huey, with a service seam between modules and APIs added per named consumer.

**Sources**: [The app architecture pattern](../model/app-architecture-pattern.md).

**Last updated**: 2026-12-11

---

## The rules

- **Service seam** — cross-app work goes through each app's `services.py`, never view-to-view.
- **Composition by installed modules** — a module is present exactly when its app is installed; never a flag or toggle.
- **Server-generated UI** — templates plus HTMX partials, light Alpine, Tailwind; no single-page app.
- **Background work** goes through the queue.
- **API per consumer, not per model.** The gating question: who consumes this besides our own pages?
- **Enforced by machinery** — import contracts and a CI route check, not reviewer attention.

## Why not API-first

It doubles every feature's surface for an MVP whose only client is its own pages, and fights a hypermedia stack. If the product is itself an API, the committee decides that explicitly at planning time.

## The stack is a reference

The pattern's rules carry to another stack; the reference stack is a worked, coherent choice.

## Related pages

- [Pattern reuse](pattern-reuse.md)
- [Planning committee](planning-committee.md)
- [Closing gate](closing-gate.md)
- [Glossary](glossary.md)
