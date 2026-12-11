# The wiki pattern

**Summary**: Every repo carries an LLM-maintained wiki — immutable raw sources, compiled pages that cite them, an inbox, and a schema — entered at `docs/index.md`, based on Andrej Karpathy's LLM wiki pattern.

**Sources**: [Documentation schema](../schema/README.md), [wiki schema](../schema/wiki-schema.md), [continuous improvement](../model/continuous-improvement.md).

**Last updated**: 2026-12-11

---

## Credit

The pattern is Andrej Karpathy's LLM wiki pattern, adapted for this factory. The canonical source is his idea file, [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (April 2026).

## Layers

- `docs/raw/` — immutable sources; superseded ones are deleted, git is the archive.
- `docs/wiki/` — compiled, linked pages that cite their sources, with `index.md` (the catalog, read first) and `log.md` (append-only).
- `docs/inbox/` — dropped notes, moved to `processed/` once filed.
- `docs/schema/` — the operating rules.
- A flat form exists for small repos and graduates to the layered form as it grows.

## Operations

- **Ingest**: read the source, write or update summary and concept pages, link them, update the index, append to the log, move the inbox note.
- **Question answering**: read the index first, synthesize from pages, cite them, say so when the wiki lacks the answer, and file valuable answers back.
- **Lint**: mechanical checks (broken links, orphans, index drift, page format) are a script; judgment checks (contradictions, stale claims) are the conductor's and surface to the owner as exceptions.

## Why it matters

Synthesis is paid once. Seats read a compiled context brief at dispatch instead of rediscovering context, and a nightly sweep keeps the wiki honest against merged work.

## Related pages

- [Continuous improvement](continuous-improvement.md)
- [Conductor and seats](conductor-and-seats.md)
- [Glossary](glossary.md)
