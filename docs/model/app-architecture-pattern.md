# The app architecture pattern

The shape of an application the factory builds. On the pattern's **reference stack** — Django + HTMX + Alpine + Tailwind + Huey — apps are built as a **modular monolith, HTMX-first**, not API-first. API-first doubles every feature's surface (serializer, viewset, and frontend wiring) for an MVP whose only client is its own pages, and it fights the stack: HTMX is a hypermedia approach, and the server-generated page is the interface.

The stack is the pattern's reference stack, offered as a worked, coherent choice. The pattern's rules — modules, a service seam, composition by installed modules, API per consumer, enforcement by machinery — are what carry over if you choose another stack.

**This is one app pattern, not the app pattern.** It is the pattern the factory behind 10GOTO10 runs today, published because a worked example teaches better than an abstraction. The factory model itself is stack-agnostic: what the model requires is that an adopter *has* a pattern — declared, coherent, and enforced by machinery rather than by noticing — because the committee, the review stations, and the gate all check work against it. Adopt this pattern, adapt it, or bring your own; a factory whose apps follow a different named pattern is still this factory.

## The rules

- **Modules with a service seam.** Each Django app is a module. Cross-app work goes through plain functions in that app's `services.py` — never view-to-view, never reaching into another app's internals. Shared models and foreign keys across apps are normal. Business operations live in services: one obvious place to change behavior, one obvious place to test it. The seam is also what makes session work decomposable — parallel agents take one module each without colliding.
- **Composition by installed modules.** A module is present in an app exactly when its Django app is listed in `INSTALLED_APPS` (with its URL include wired); composing a new app from the reference implementation means choosing that list. Module presence is never a settings flag, an environment variable, or a runtime toggle — an unused module is absent, not disabled.
- **UI is server-generated.** Templates plus HTMX partials; light client-side behavior with Alpine; Tailwind for styling; no single-page app and no separate frontend build.
- **Background work goes through the queue.** Long-running and scheduled tasks run on Huey, not in request handlers.
- **API per consumer, not per model.**
- **Times are the viewer's.** Timestamps are stored in UTC and rendered in the viewer's local zone; no page hardcodes the deployment's zone. REST endpoints are added only where a named non-browser consumer exists — an edge device, a mobile app, a partner webhook. When a consumer arrives later, the service layer is exposed through the API framework — an addition, not a refactor.
- **The exception is a product decision.** If an app's product *is* an API, API-first is decided explicitly by the committee at planning time. The gating question for every app: **"Who consumes this besides our own pages?"**
- **Enforced by machinery, not reviewers.** The pattern is upheld by deterministic sensors on every PR, not by reviewer attention: import contracts encode the module-boundary and service-seam rules, and a CI check requires any new API route to name its consumer. A standard enforced by noticing decays at exactly the rate agent volume grows; a linted one does not.

## A small invented example

An app called `shop` with three modules:

```
shop/
├── catalog/        products, prices
│   ├── models.py
│   ├── services.py     get_price(product_id), list_products(...)
│   └── views.py
├── orders/         carts, checkout
│   ├── models.py       Order.product -> catalog.Product (FK is fine)
│   ├── services.py     place_order(cart, customer)
│   └── views.py
└── notifications/  email and in-app notices
    ├── services.py     send_order_confirmation(order)
    └── tasks.py        Huey task wrapping the send
```

- `orders.views` may call `orders.services.place_order(...)`. `place_order` may call `catalog.services.get_price(...)` and `notifications.services.send_order_confirmation(...)`.
- `orders.views` importing `catalog.views` — or `catalog.models` internals beyond a FK — fails the import contract in CI.
- A barcode-scanner device needs to submit orders. That is a named consumer, so an API route is added that calls `orders.services.place_order`, and the CI route check requires the route to declare `consumer="barcode-scanner"`. No other model gets an endpoint just because it exists.
- A deployment without notifications simply omits `notifications` from `INSTALLED_APPS`; it is absent, not disabled.

An import-contract sketch (the exact tool and syntax are the adopter's choice):

```
contract: services seam
  forbid: <app>.views  ->  <other app>.views
  forbid: <app>.*      ->  <other app>.(views|internal helpers)
  allow:  <app>.*      ->  <other app>.services
```

## How this connects to the rest of the model

- Every execution spec is written against the pattern; deviations are explicit committee decisions (see [planning committee](planning-committee.md)).
- The contract and route checks are required CI checks at the gate (see [closing gate](closing-gate.md)).
- The pattern has a reference implementation and a pattern version; new apps derive from it and record the version (see [pattern reuse and deviation](pattern-reuse-and-deviation.md)).
