---
name: obsidian-vault
description: Search, create, and manage notes in Penny's Obsidian vault using wikilinks and index notes. Use whenever the user wants to capture a thought, look up a past note, or connect ideas together.
---

The vault lives at `C:\Users\Ricardo\Penny\vault`. It uses a flat structure — no folders — with notes connected by `[[wikilinks]]` instead.

## Conventions

- **Title case filenames**: `Weekly Review Format.md`, not `weekly-review-format.md`.
- **Index notes** aggregate a topic as a bullet list of wikilinks (e.g. `Reading Index.md`, `Journal Index.md`). Every new note should be linked from the relevant index, and every index should be linked from `Index.md`.
- **One idea per note.** If a note is trying to hold two unrelated ideas, split it.
- Link related notes at the bottom under a `## Related` heading rather than nesting folders.

## Searching

- Filename search: look for files whose name matches the topic.
- Content search: grep the vault for a term to find mentions across notes.
- Backlink search: grep for `[[Note Name]]` to find everything that links to a given note.

Always search before creating — if a close match exists, extend it instead of forking a duplicate note.

## Creating a note

1. Search first (see above).
2. Pick a title-case name that describes the idea, not the date (dated notes belong in the journal — see `daily-planning`).
3. Write a focused note — a few paragraphs at most.
4. Add `[[wikilinks]]` to related existing notes.
5. Add the new note to the appropriate index note, and confirm that index is itself linked from `Index.md`.
