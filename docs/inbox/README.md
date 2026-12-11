# Inbox

The ingest front door. Any writer — human or agent — drops one markdown note per event, decision, or finding here, named `YYYY-MM-DD-<slug>.md`. Notes are raw records: never edited after the drop.

The ingest pass files each note into the wiki or the repo's docs, cites it, and moves the note to `processed/`. Only what could not be filed cleanly is reported.

This inbox is the capture end of the factory's nothing-gets-lost rule — see [capture](../model/human-in-the-loop.md#capture--nothing-lives-in-a-head) in the human-in-the-loop page.
