# Agent entry point

Start at the [documentation index](docs/index.md) — every document collection in this repo is linked from there.

- Wiki schema — how to ingest, write, cite, and lint: [docs/schema/wiki-schema.md](docs/schema/wiki-schema.md)
- Wiki index — read first for what the repo already knows: [docs/wiki/index.md](docs/wiki/index.md)
- Notes for ingest go in `docs/inbox/`, one markdown file per note.

## Standing rules for working in this repo

- **Abstract only.** This repo describes a factory model in the abstract. Use roles (owner, conductor, seats), not people; use roles for tools ("the control plane", "a review bot", "the git host"). The one named reference stack is the app pattern's: Django + HTMX + Alpine + Tailwind + Huey.
- **No operational specifics.** No hostnames, network details, accounts, prices, client or product names, or internal issue, PR, session, or thread identifiers.
- **Update the index and the log.** Every change to the model updates `docs/wiki/index.md` and `docs/wiki/log.md` in the same change.
- **The model's canonical home is `docs/model/`.** Wiki pages compile from it and cite it; do not write parallel copies.
- **Never edit `docs/raw/`.** Raw sources are immutable.
- **Links are relative markdown links**, never wikilinks.
- **No external contributions are accepted** — see [CONTRIBUTING.md](CONTRIBUTING.md). Changes arrive through the steward's own process, and are leak-checked before they are pushed.
