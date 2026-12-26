# Wiki schema

How agents operate a repo's wiki. The folder standard itself is in [README.md](README.md). Based on Andrej Karpathy's LLM wiki pattern, adapted for the 10GOTO10 factory.

## Purpose

The wiki is the repo's compiled knowledge base: structured, interlinked markdown that agents create and maintain from the raw layer — source documents, issues, specs, committee reports, and pull requests. The owner curates the sources, reviews by exception, and guides the analysis. Any factory seat may work the wiki; the schema is the same for all of them.

## Folder structure

```
docs/raw/             -- source documents (immutable — never modify these)
docs/wiki/            -- markdown pages maintained by agents
docs/wiki/index.md    -- catalog of the entire wiki; read this first
docs/wiki/log.md      -- append-only record of all wiki operations
docs/inbox/           -- notes dropped for ingest; filed notes move to docs/inbox/processed/
docs/schema/          -- this schema and the repo's other operating rules
```

## Ingest workflow

New material arrives two ways: a note dropped in `docs/inbox/`, or a source document added to `docs/raw/`. To ingest:

1. Read the full source.
2. Create or update a summary page in `docs/wiki/` for the source.
3. Create or update concept pages for each major idea or entity it touches.
4. Link related pages with standard relative markdown links (see Rules).
5. Update `docs/wiki/index.md` with new pages and one-line descriptions.
6. Append an entry to `docs/wiki/log.md` with the date, the source, and what changed.
7. If the source was an inbox note, move it to `docs/inbox/processed/`.

A single source may touch 10–15 wiki pages. That is normal. Ingest does not wait on discussion: file what files cleanly, and flag anything ambiguous in the log and the ingest digest — the owner reviews exceptions, not every page.

## Page format

Every wiki page follows this structure:

```markdown
# Page Title

**Summary**: One to two sentences describing this page.

**Sources**: The raw documents, issues, PRs, or commits this page draws from.

**Last updated**: Date of most recent update.

---

Main content goes here. Use clear headings and short paragraphs.

Link to related pages throughout the text.

## Related pages

- [Related Concept](related-concept.md)
- [Another Page](another-page.md)
```

## Citation rules

- Every factual claim cites its source, as a link to the raw document, issue, PR, or commit it rests on.
- If two sources disagree, note the contradiction explicitly — do not silently pick one.
- If a claim has no source, mark it as needing verification.

## Question answering

When asked a question the wiki may cover:

1. Read `docs/wiki/index.md` first to find the relevant pages.
2. Read those pages and synthesize an answer.
3. Cite the specific wiki pages the answer rests on.
4. If the answer is not in the wiki, say so clearly.
5. If the answer is valuable, file it back as a new or updated wiki page, so answers compound over time.

## Lint

Lint runs on a cadence and on request. Mechanical checks — broken links, orphan pages, index drift, page-format violations — are deterministic and belong to a script. Judgment checks belong to the conductor:

- Contradictions between pages
- Concepts mentioned in pages that lack their own page
- Claims that may be outdated based on newer sources
- Pages whose sources no longer say what the page claims

Report findings as a numbered list with suggested fixes. Findings surface to the owner as exceptions; the wiki is not blocked on them.

## Rules

- Never modify anything in `docs/raw/`. Deleting a superseded document is the owner's decision, not an agent's — agents flag it; on the owner's approval it is deleted, and git history is the archive.
- Always update `docs/wiki/index.md` and `docs/wiki/log.md` after changes.
- Links are standard relative markdown links, never wikilinks, so pages navigate on the git host and in any markdown viewer alike.
- Page names are lowercase with hyphens (e.g. `machine-learning.md`).
- Write in clear, plain language.
- When uncertain about how to categorize something, file your best judgment and flag it in the log rather than stalling.
