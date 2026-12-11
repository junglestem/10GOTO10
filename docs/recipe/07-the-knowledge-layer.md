# Stage 7 — The knowledge layer

**Label: baseline** (proven in operation). Part of the factory bootstrap; the sequence is in [README.md](README.md).

## What you are building

Every repo in the factory carries the same small knowledge structure, so that any seat can orient itself in one read and the factory's memory compounds instead of evaporating when a session ends. This is the LLM-wiki pattern: immutable raw sources, a compiled wiki that cites them, an inbox for new notes, and a schema that tells agents how to work it. The model view is in [continuous improvement](../model/continuous-improvement.md); the folder standard is in [the schema](../schema/README.md) and the operating rules in [wiki-schema.md](../schema/wiki-schema.md).

## Steps

1. **Scaffold the layers in each repo.** Create `docs/raw/`, `docs/wiki/`, `docs/inbox/` (with `processed/`), and `docs/schema/`. Copy the schema documents from [../schema/](../schema/README.md) unchanged, and the three layer READMEs (`docs/raw/README.md`, `docs/inbox/README.md`, `docs/inbox/processed/README.md`).
2. **Write the front door.** Create `docs/index.md`: one line per document collection, each linked. Add the rule that a new collection is added to the index when it is created. A repo whose living documentation is small may run the flat form described in the schema README and graduate later.
3. **Seed the wiki catalog and log.** Create `docs/wiki/index.md` (catalog of pages, one line each) and `docs/wiki/log.md` (append-only, one entry per ingest).
4. **Write the agents' entry file.** Put an `AGENTS.md` at the repo root from [../../templates/agents-md-snippet.md](../../templates/agents-md-snippet.md): the binding paragraph (if you keep a standards document), then a pointer to `docs/index.md` and the wiki schema. Keep it short; it is read at the start of every session.
5. **Run one real ingest.** Drop one real note in `docs/inbox/` — a decision, a finding, a short summary of something the team just learned — named `YYYY-MM-DD-<slug>.md`. Have a seat follow the ingest workflow in the schema: read it, create or update a summary page, update concept pages, add relative links, update the index, append to the log, and move the note to `docs/inbox/processed/`. Every factual claim on the new pages cites its source.
6. **Add the lint pass.** Mechanical checks — broken links, orphan pages, index drift, page-format violations — are a script: write it once, run it on a schedule and in CI. Judgment checks — contradictions between pages, concepts with no page, claims stale against newer sources, pages whose sources no longer say what they claim — belong to the conductor, who reports them to the owner as a numbered list of exceptions. The wiki is never blocked on lint findings.

## Decisions

- **Full form or flat form** per repo. Default to full for anything with a lifetime beyond a few weeks.
- **Who may edit the wiki.** Any seat may; the schema is the same for all. The owner reviews by exception, not every page.
- **Viewer.** Pages are plain markdown with relative links, so they read the same on the git host and in any local markdown viewer. The owner may review and edit on their own clone; the repo remains the record.

## Pitfalls

- Wikilinks. Use standard relative markdown links so pages navigate everywhere.
- Editing raw sources. Corrections land as new documents or as wiki pages that supersede them.
- Letting the index drift. Every page is added to `docs/wiki/index.md` the moment it is filed; the lint script catches the misses.
- Keeping an in-tree archive. Superseded documents are deleted on the owner's decision; git history is the archive.
- Re-deriving context every session. The point of the layer is a maintained **context brief** per product that seats read at dispatch (see [agent fleet](../model/agent-fleet.md)).

**Done when** a dropped note has been ingested: filed in the wiki with citations, listed in the index, recorded in the log, and moved to `processed/`, and the lint script runs clean (or its findings are filed as exceptions).

Next: [Stage 8 — The work record](08-the-work-record.md).
