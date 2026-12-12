---
name: search
description: Find a file on this computer from a plain description, like Spotlight with research behind it — "the medical review from 2006", "that contract with the blue logo", "the drone footage from the lake". Turns the request into terms, synonyms, dates and kinds, searches the index and the platform's own search (Spotlight, Windows Search, locate, Tracker, Baloo, Everything), opens the best candidates to confirm, and returns ranked results with the evidence for each.
---

# search

The core skill of `rasa.module.files`. The person describes a file the way they
remember it; you do the research a good assistant would, and come back with
the best matches and why each one matches.

The tool is `.rasa/bin/files` (it searches, ranks and inspects; you think).
The brain map is in `.rasa/local/files/`: `AREAS.md` (where each kind of work
lives on this machine), `LEXICON.md` (the person's own words → places, people,
projects), `PLATFORM.md` and `VOLUMES.md` (what this host is and has).

## Behavior contract

- **Research, don't just query.** One literal search is a first step, not the answer. Try the person's words, then what the document would actually say, then where it would live.
- **Every result carries evidence:** the matching text, the folder, the date, the metadata. Never just a path.
- **Say what you searched and what you couldn't.** Unindexed volumes, a backend that is down, scans with no text, excluded folders. "Not found" without that list is not an answer.
- **Read-only.** Finding never moves, renames, opens in an app, or edits a file. Managing is the `files-manage` skill, and only with approval.
- **Private stays private.** Results and previews stay in this conversation; never paste a document's contents anywhere else or into a commit.

## Process

1. **Load the map.** Read `.rasa/local/files/LEXICON.md` and `AREAS.md`. Translate the person's words through them: "the Hart case" → `~/Documents/Cases/2006-Hart/`; "my edits" → the video work area. If `.rasa/local/files/` doesn't exist, run the `files-setup` skill first (or, if they're in a hurry, search with `--backend native,name` and say the index isn't built).
2. **Break the request into facets:**
   - **Subject terms**, plus how the document itself would phrase it. "Medical review" → `medical review`, `medical examination`, `IME`, `independent medical`, `physician review`, `chart review`, `peer review`, `evaluation`, `assessment`. Add names, places, case numbers and organisations.
   - **Time.** "From 2006" → `--year 2006`. Treat the year as a clue, not a wall: copies carry newer dates, so the tool also credits the year appearing in the path or text.
   - **Kind.** "Document" → `--kind document,pdf`. A paper record might be a scan, so add `image` when scans are plausible. Photo or video work → `image`, `video`, `video-project`, `design`.
   - **Place.** Narrow with `--in <folder>` when the map says where this kind of work lives. Run without it if nothing turns up.
3. **Round 1, precise:** `.rasa/bin/files search <core terms> --year … --kind … --json`. All terms must match.
4. **Round 2, wide:** `--any` with the synonyms; drop `--in`; widen the kind; relax the date to ±1–2 years when the person was unsure. Run it even if round 1 found something, to catch the version they actually meant.
5. **Confirm the top candidates** (usually 5–10): `.rasa/bin/files inspect <path> --json`. Read the preview and the metadata (title, authors, where it was downloaded from, page count). For images that may be scans, add `--ocr`. Drop what doesn't really match, and move up what clearly does.
6. **Answer** with a ranked table: rank, file name, folder, date, why it matches (a short quote or the metadata that proves it), and confidence (high, medium or low). Give the best match first and say plainly how sure you are. Then list what you searched and what you couldn't reach.
7. **Learn.** When the person confirms a file, run `.rasa/bin/files remember <path> --query "<their words>"`. If you learned a durable fact (a person's name maps to a folder, "the Hart case" means X, legal files live on the external drive), offer a one-line addition to `LEXICON.md` or `AREAS.md`. Add it only once they agree.

## What NOT to do

- Don't stop at the first literal query, and don't drop a candidate only because its date is off.
- Don't present a result you haven't checked against the request (path and name alone are not proof for anything but a filename search).
- Don't read folders the config excludes or the rules mark private (keys, keychains, browser profiles, mail stores) to widen a search.
- Don't move, rename, open, edit or delete anything.
- Don't invent matches. If nothing fits, say so, with what you tried, and suggest what would help: a word that would be in it, a rough date, where it might have come from, or indexing another volume.

## Done when

- The person has a ranked list with evidence, a best match and an honest confidence, or a clear "not found" with everything that was searched.
- A confirmed find has been recorded with `files remember`, and any durable lesson has been offered for the map.
