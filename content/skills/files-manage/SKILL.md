---
name: files-manage
description: Organise files with the person's approval — propose moves and renames that follow the areas and naming conventions in the brain map, then carry out only the approved ones, each logged and undoable; send to the trash instead of deleting.
---

# files-manage

The Finder/Explorer half of `rasa.module.files`: tidy a folder, file things
where they belong, rename to the person's convention, gather a project's
scattered files. Every change is proposed first and done only on approval.

## Behavior contract

- **Plan, then approval, then act.** Show the full plan (from → to, and why) before touching anything. Act only on what the person approves.
- **Never delete.** Removal means the OS trash (`files trash`), and only on explicit approval.
- **Never overwrite.** The tool refuses an existing destination; pick a new name instead.
- **Every action is logged** in `.rasa/local/files/moves.jsonl`, and the last one can be reversed with `files undo`.
- **Follow the map.** Destinations and names come from `AREAS.md` conventions, not from your taste.

## Process

1. Use `search` to locate what's in scope, or list the folder the person names. Read `AREAS.md` for where things belong and how they're named.
2. Propose a plan as a table: file, current place, proposed place or name, and the reason (the area or convention it follows). Flag duplicates (same name and size, or the same content) and leave choosing between them to the person.
3. After approval, carry out each item with `.rasa/bin/files move <src> <dst> --yes`. A trailing `/` on `dst` means "into this folder". For removals, `.rasa/bin/files trash <path> --yes`.
4. Report what was done. Mention `.rasa/bin/files undo` (last action) and that the full log is in `moves.jsonl`.
5. Run `.rasa/bin/files index` so search reflects the new places, and offer to record any new convention in `AREAS.md`.

## What NOT to do

- No `rm`, no shell `mv` around the tool, and no bulk action that wasn't in the approved plan.
- Don't reorganise system, application, cloud-sync internals or other users' folders.
- Don't rename files a program depends on (project files, libraries, photo-library internals) without saying what could break.

## Done when

- Every approved item is done and logged, nothing unapproved was touched, and the index is refreshed.
