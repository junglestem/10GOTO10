# Contributing

## Stewardship

jungleSTEM is the steward of 10GOTO10. The model is published by its steward, and changes to it arrive through the steward's own factory process.

## External contributions

The repo is public to read and copy under the [Apache License 2.0](LICENSE). **External contributions are not accepted** at this time: please do not open pull requests with changes to the model. You are welcome to fork, adapt, and build on it under the license. Where you find a defect or gap, an issue describing it is the most useful thing to leave, though the steward is under no obligation to act on it.

Because there are no external contributions, there is no contributor sign-off or license-assignment step. Anything the steward publishes here is licensed under Apache 2.0 on the way in and on the way out.

## How the steward changes the model

- **Index and log in the same change.** Any change to the model updates the wiki index (`docs/wiki/index.md`) and the wiki log (`docs/wiki/log.md`) in the same pull request. A change that leaves them untouched is incomplete. See [docs/schema/wiki-schema.md](docs/schema/wiki-schema.md).
- **Abstract only.** Everything in this repo describes the model in the abstract: roles instead of people, roles instead of products. No operational specifics belong here.
- **Docs follow the front-door rule.** A new collection is linked from [docs/index.md](docs/index.md) when it is created.
- **The owner merges.** Nothing is merged without the owner's own approval.

## Leak check

Before a steward-side change is pushed, the change is checked against a case-insensitive denylist. The check must come back clean, or every hit must be fixed or explained in the pull request body. The denylist covers:

- names of internal systems, operational repositories, hosts, and networks;
- names of people, clients, and sibling products;
- pricing and currency figures;
- internal issue, pull-request, session, and thread identifiers, and internal standards identifiers;
- attribution wording outside the files that are meant to carry it (the README, this file, `NOTICE`, `LICENSE`, and `docs/guide/about.md`).

The owner also reads the full diff of any change before merging it.
