# Documentation schema

The standard folder structure for a repo's knowledge base, and the rules for working in it. This is the layered "LLM wiki" form: raw sources, a compiled wiki, an inbox, and a schema. The operating rules for the wiki itself are in [wiki-schema.md](wiki-schema.md).

## Layers

- `docs/raw/` — source documents, read-only, never modified. There is no in-tree archive: a document that stops conforming is deleted, and git history is the archive.
- `docs/wiki/` — compiled markdown pages maintained by agents: linked, indexed in `docs/wiki/index.md`, each page citing its sources (issue, PR, commit, or raw document). `docs/wiki/log.md` is the append-only ingest log.
- `docs/inbox/` — notes dropped for ingest; filed by the ingest pass and moved to `docs/inbox/processed/`.
- `docs/schema/` — this standard and the repo's other operating rules.
- **Flat form (small repos):** a repo whose living documentation is small runs flat — canonical living pages directly under `docs/`, dated records in `docs/worklog/` and `docs/committee/`, front door at `docs/index.md`, and no `raw/`/`wiki/`/`inbox/` layers. It graduates to the layered form above when its size demands it.

## Rules

- The repo is the single source of truth. Nothing here is mirrored elsewhere as the record.
- `docs/index.md` is the front door: every document collection in the repo is linked from it, and a new collection is added to it when it is created.
- **Compaction:** living documents are kept compact — one canonical page per topic, overlapping pages merged into the canonical page, redundancy cut. The front-door index maps the whole living tree on one screen. A smaller, denser tree beats a complete one; history lives in git, not in the tree.
- Links are standard relative markdown links, never wikilinks, so pages navigate on the git host and in any markdown viewer alike.
- Every wiki page is added to `docs/wiki/index.md` when it is filed.
- Raw documents are never edited. Corrections land as new documents, or as wiki pages that supersede them.
- Documents that stop conforming to this standard are deleted on the owner's decision; git history is the archive.
