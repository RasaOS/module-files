# Changelog — module-files

## 0.1.0 — 2026-12-12

First release: a host file-manager mini brain.

- **Skills:** `search` (deep research for a file from a description), `files-setup`, `files-index`, `files-manage`.
- **Tool** `.rasa/bin/files` (Python standard library):
  - `probe`: OS, volumes, backends with live health, extractors.
  - `index`: incremental; FTS5 over names, folders and extracted text; macOS bundles counted as one item.
  - `search`: index, plus Spotlight / Windows Search, plus locate / Everything / Baloo / Tracker / Recoll, merged. Ranked by rank, backend agreement, date (range, then year in path or text) and past finds. Backends a probe found dead are skipped and reported.
  - `inspect`: metadata, Spotlight attributes, text preview, `--ocr`.
  - `remember`, `status`.
  - `move`, `trash`, `undo`: dry run by default; never overwrites, never deletes; logged.
- The map (`AREAS.md`, `LEXICON.md`) is seeded as project-owned; the index is the project-local corpus `files` (canon SA-038).
- Tested on macOS 26:
  - Fixture tree: docx/pdf/txt found by content with the year boost; synonyms with `--any`; folder filter; inspect reads the PDF; move into a new folder, then undo; a taken destination is refused; trash is a dry run without `--yes`; `remember` lifts a past find.
  - Real tree: 18,552 files in 163 s, incremental run in 4 s, Spotlight probe and search live.
- Fixed during testing:
  - A folder named `app` was taken for an `.app` bundle.
  - bm25 scores rounded to 0, so the index now ranks by position.
  - `dst/` onto a missing folder produced a file.
  - `remember` wrote swapped columns.
  - A broad Spotlight probe hung; the check is now a trivial query with a 10 s limit.
- The core skill is `search`, not `find`: `rasa.domain.writer` already ships `/find`, and two Elements must not ship the same skill name.
- Not tested yet: Windows and Linux backends (the code paths exist; first users there should report).
