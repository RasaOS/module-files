# CLAUDE.md — module-files

You are in **`rasa.module.files`**: the source of a host file-manager module.
It is a brain (skills + rules) with one deterministic tool (`content/bin/files`).

## Rules

1. **Skills think; the tool does the parts with one right answer.** Search ranking, extraction, probing and moves belong in `content/bin/files`. Interpretation (what the person means, synonyms, judging candidates) belongs in the skills.
2. **Standard library only** in `content/bin/files`, and it must keep working on macOS, Windows and Linux. A platform feature that's missing degrades to a note, never a crash.
3. **Privacy and safety are invariants:** no network, no deletes, no overwrites, an undo log for moves, the index gitignored, default exclusions kept.
4. **Field-neutral.** Nothing legal-, medical- or media-specific in the skills beyond examples. Fields extend the map (`AREAS.md`, `LEXICON.md`) in their own projects.
5. **One version everywhere:** `VERSION`, `rasa.json`, the top `CHANGELOG.md` heading, the README `**Version:**` line.
6. **Gate:** `<rasa.core checkout>/content/bin/rasa check --root .` must pass (it runs `bin/check-manifest`). Test the tool against a scratch tree (see the CHANGELOG for the cases) before tagging.
