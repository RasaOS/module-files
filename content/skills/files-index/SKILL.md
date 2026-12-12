---
name: files-index
description: Refresh the file index — pick up new, changed and deleted files across the configured roots, add a new drive or folder, or rebuild from scratch; then report what changed.
---

# files-index

Keeps the `files` corpus current. Indexing is deterministic, so this skill
mostly decides *what* to index and reports the result.

## Behavior contract

- **Incremental by default.** Only files whose size or modification time changed are re-read.
- **New roots need the person's agreement.** Adding a drive or folder is their call.
- **Report honestly:** what was scanned, indexed and removed, and anything skipped.

## Process

1. `.rasa/bin/files status`: when did the last run happen, which roots, how many files.
2. Pick the run:
   - **Routine:** `.rasa/bin/files index`.
   - **A new folder or drive:** add it to `roots` in `.rasa/local/files/config.json` (once the person agrees), then run `.rasa/bin/files index`. For a one-off, `--root <dir>`.
   - **Something looks wrong** (stale hits, extractor just installed): `.rasa/bin/files index --full`.
   - **Huge first pass:** `--max-files N` caps a run. A capped run never removes entries, so finish with an uncapped run.
3. Report the JSON summary (scanned, indexed, removed, seconds) and the new `status` counts. If a volume is missing (unplugged drive), say its entries were kept and will be pruned only when it's back and re-indexed. If a root is missing, the tool skips it.
4. If the person wants indexing to happen on its own, offer a rasa function (`.rasa/bin/rasa new function files-reindex` whose `run` calls `.rasa/bin/files index`), triggered on a schedule or a hook. Set it up only once they agree.

## What NOT to do

- Don't index excluded or private areas to "be thorough".
- Don't delete the index to fix a problem; use `--full`.

## Done when

- The index reflects the agreed roots, and the person has seen the summary.
