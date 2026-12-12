# Files rules

How `rasa.module.files` works on a host. It is a mini brain: a host file
manager that learns the machine and the person's work, keeps an index, and
finds files from a plain description.

## What lives where

| Thing | Home | Owner |
|---|---|---|
| The tool | `.rasa/bin/files` | module (refreshed on install) |
| These rules | `.rasa/rules/module-files/files-rules.md` | module |
| Platform + volumes | `.rasa/local/files/PLATFORM.md`, `VOLUMES.md` (written by `files probe --write`) | generated |
| Backend health | `.rasa/local/files/backends.json` (written by every `files probe`) | generated |
| Work areas | `.rasa/local/files/AREAS.md` | project (learned with the person) |
| Their words | `.rasa/local/files/LEXICON.md` | project |
| What to index | `.rasa/local/files/config.json` | project |
| Move log | `.rasa/local/files/moves.jsonl` | written by `files move`/`trash` only |
| The index | corpus `files`: `.rasa/local/corpora/files/` (`corpus.json` + `data/index.db`, gitignored) | generated, private |

The map (areas, lexicon) is **brain**: small and readable, it teaches where
things are. The index is a **corpus** (canon SA-038): large, tabular, and
growing on its own. Find it with `rasa corpus path files index` and cite it as
`corpus:files/index/<path>`.

## Privacy

- The index and every preview stay on this host. Never commit `data/`, copy the database elsewhere, or paste document contents outside the conversation.
- Default exclusions cover keys and credentials (`.ssh`, `.gnupg`, `.aws`, keychains), caches, app containers, mail and message stores, `node_modules`, `.git` and the trash. Don't remove an exclusion without the person asking.
- If this project's repo is pushed anywhere, `AREAS.md` and `LEXICON.md` reveal folder names; say so, and offer to gitignore `.rasa/local/files/`.

## Safety

- Finding is read-only. Managing is proposal, then approval, then a logged action.
- No deletes: removal goes to the OS trash. No overwrites: a taken destination is refused.
- `files undo` reverses the last logged move (and, on macOS, a trash).

## Search method

1. Index (FTS5 over file names, folder names and extracted text), the platform's own search (Spotlight via `mdfind`, Windows Search via its SystemIndex), and name search (`plocate`/`locate`, `es`, `baloosearch`, `tracker3`, `recollq`). All three run and are merged.
2. Ranking:
   - **Base score:** rank within each backend, plus agreement between backends.
   - **Date:** a match in range multiplies the score; the year appearing in the path or text counts too. A date outside the range lowers the score but never drops the file, because copies carry newer dates.
   - **History:** previous confirmed finds rank higher.
3. A backend the last `files probe` found not answering is skipped, and the skip is reported.
4. Text extraction: plain text and code; docx/xlsx/pptx/odt/pages (zip XML); PDF with `pdftotext`; doc/rtf with `textutil` (macOS); images by OCR (`tesseract`) on `inspect --ocr` only.

## Extending

A domain or role can add areas and lexicon entries for its field (legal:
matters, clients, Bates ranges; media: shoots, edits, exports) by asking the
person and editing the map. Field-specific *rules* go in the domain's own
rules, not here.
