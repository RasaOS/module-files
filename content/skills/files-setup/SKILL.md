---
name: files-setup
description: Set up the files module on this computer — learn the platform and volumes, check which native search exists (Spotlight, Windows Search, locate, Tracker, Baloo, Everything), map where each kind of work lives (legal, code, photo, video, music, finance…), choose what to index, and build the first index.
---

# files-setup

The first run of `rasa.module.files` on a host, and the one to repeat when the
machine changes (a new drive, a new OS, a new kind of work). It fills the brain
map in `.rasa/local/files/` and builds the `files` corpus (the index).

## Behavior contract

- **Learn before indexing.** Platform and volumes first, then the person's kinds of work, then what to index.
- **The person decides what gets indexed.** Propose roots and exclusions; don't index a volume or a private area they haven't agreed to.
- **Nothing leaves the host.** The index is local and gitignored. Say so when you set it up.
- **Map from evidence.** Propose areas from what the folders actually contain, and ask about anything you can't tell.

## Process

1. **Platform:** `.rasa/bin/files probe --write`. Read the `PLATFORM.md` and `VOLUMES.md` it writes. Tell the person the OS, the volumes, and which native search answers. Then give the advice for their platform:
   - **macOS:** if Spotlight isn't answering, `sudo mdutil -i on /System/Volumes/Data` (or System Settings → Siri & Spotlight). External drives need Spotlight enabled per volume.
   - **Windows:** Windows Search covers indexed locations (Settings → Search → Searching Windows). The free *Everything* tool (`es.exe` on PATH) adds instant name search.
   - **Linux:** `plocate` (`sudo updatedb`) for names; Tracker (GNOME), Baloo (KDE) or Recoll for content.
   - **Extractors:** `pdftotext` (poppler) for PDFs; `tesseract` for OCR of scans.
2. **Survey the work.** List the top two levels of the home folder and each data volume (names, plus rough counts by kind — `ls`, or a capped index run: `.rasa/bin/files index --init --root <dir> --max-files 2000` followed by `.rasa/bin/files status`). From that, propose the person's **areas**: where legal documents, code, photo or video projects, music, finance, school and so on live, plus naming habits (`2006-Hart/`, `YYYY-MM-DD` prefixes).
3. **Ask** what's missing: other drives, cloud-synced folders (iCloud Drive, Dropbox, OneDrive, Google Drive), archives, or kinds of work you didn't see. Ask what must never be indexed.
4. **Write the map.** Fill `.rasa/local/files/AREAS.md` (one section per area: where it is, what's in it, naming conventions, the file kinds) and start `LEXICON.md` with any names they used (people, cases, clients, projects → folders).
5. **Configure.** Edit `.rasa/local/files/config.json`: `roots` (the agreed folders and volumes), `excludes` (keep the defaults; add theirs), `max_text_kb` (64 is a good default; lower it for huge archives).
6. **Build the index.** `.rasa/bin/files index --init`. Large homes take minutes (about 100 files a second with text extraction); later runs only pick up changes. Then `.rasa/bin/files status`, and report the counts by kind.
7. **Check:** `.rasa/bin/rasa check` (the `files` corpus should now resolve). Try one real `search` with the person.

## What NOT to do

- Don't index whole system volumes, other users' homes, or anything excluded by the rules (keys, keychains, browser profiles, mail and message stores) unless the person explicitly asks.
- Don't commit the index. `.rasa/local/corpora/files/data/` is gitignored; keep it that way.
- Don't guess areas you haven't seen evidence for. Ask.

## Done when

- `PLATFORM.md`, `VOLUMES.md`, `AREAS.md` and `config.json` exist and reflect what the person agreed.
- `files status` shows an index, `rasa check` passes, and one test `search` works.
