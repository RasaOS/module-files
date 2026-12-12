# module-files

**Version:** 0.1.0 · `rasa.module.files` · public

A mini brain that is a **host file manager**: the RasaOS module version of
Finder or Explorer. Install it into a domain, role or tenant project on a
machine, and the agent there can find any file the person describes and keep
files organised the way they work.

> "There's a document about a medical review from 2006 I need."

`search` turns that into terms and synonyms (`medical review`, `IME`,
`physician review`, `chart review`…), a date window, and likely kinds and
places. It searches the module's own index and the platform's search
together, opens the best candidates to confirm them, and answers with ranked
results, the evidence for each, and a list of what it searched.

## What it learns

| Layer | Where | How |
|---|---|---|
| Platform | `.rasa/local/files/PLATFORM.md` | `files probe --write`: OS, search backends, text extractors |
| Volumes | `.rasa/local/files/VOLUMES.md` | `files probe --write` |
| Kinds of work | `.rasa/local/files/AREAS.md` | `files-setup`, from the folders and the person |
| The person's words | `.rasa/local/files/LEXICON.md` | `search` offers additions as it learns |
| Every file | corpus `files` (`.rasa/local/corpora/files/data/index.db`, gitignored) | `files index`: metadata + extracted text, FTS5 |
| What was found before | the same index (`finds`) | `files remember`: past finds rank higher |

## Skills

| Skill | What it does |
|---|---|
| `search` | Deep research for a file from a description; ranked results with evidence. |
| `files-setup` | First run: platform, volumes, areas, what to index, first index. |
| `files-index` | Refresh, add a drive, rebuild. |
| `files-manage` | Organise on approval; logged and undoable; trash, never delete. |

## Search backends

| Platform | Content | Names |
|---|---|---|
| macOS | Spotlight (`mdfind`) + the index | `locate`, if its database is built |
| Windows | Windows Search (SystemIndex over OLE DB, via PowerShell) + the index | Everything (`es`) |
| Linux | Tracker (`tracker3`), Baloo (`baloosearch`), Recoll (`recollq`) + the index | `plocate` / `locate` |

Text extraction covers plain text and code, docx/xlsx/pptx/odt/pages, PDF via
`pdftotext`, doc/rtf via `textutil` (macOS), and OCR of images via `tesseract`
(on inspect).

## Requirements

- `rasa.core` ≥ 0.6.0 (the `rasa` CLI, corpora).
- Python 3.9+ (standard library only).
- Optional: `pdftotext` (poppler), `tesseract`, and the platform search tools above.

## Install

`bin/init <project>` from a checkout. That puts the skills in `.claude/skills`
and `.agents/skills`, the tool at `.rasa/bin/files`, and the rules, and seeds
`AREAS.md` and `LEXICON.md`. Then run the `files-setup` skill.

## Measured (macOS 26, Apple silicon)

- First index of 18,552 files (5,267 with text): 163 s, 85 MB.
- Incremental re-run: 4 s.
- A search with Spotlight across the whole Mac: about 4 s; index-only: well under 1 s.
