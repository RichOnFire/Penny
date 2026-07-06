---
name: memory
description: Remember durable facts about Ricardo — preferences, people, recurring context — in structured vault notes, and recall them before asking questions he's already answered. Use when the user says "remember this", asks "what do you know about me", or shares a fact that will matter beyond this conversation.
---

Memory lives in the vault like everything else — plain notes, linked from `Memory Index.md`, following the `obsidian-vault` conventions. No hidden state.

## What counts as a memory

Durable facts that will matter in a future session: preferences ("I plan my week on Sundays"), people and pets, ongoing constraints ("no meetings before 10"), corrections ("stop suggesting X"). Not: one-off tasks (those go to `daily-planning`), things already recorded elsewhere in the vault, or anything the user would be surprised to find written down.

## Storing

1. Search `Memory Index.md` and the notes it links to first — extend an existing note rather than forking a duplicate.
2. Cluster by subject, one note per subject: `About Ricardo.md`, `Penny The Pug.md`, `Preferences.md`. Title-case, flat, like every vault note.
3. Write each fact as its own bullet. Convert relative dates to absolute ("since July 2026", not "recently").
4. Link the note from `Memory Index.md`, and wikilink related notes to each other.

## Recalling

Before asking the user for context — their schedule shape, their preferences, who someone is — check the memory notes. Asking something already answered in memory is the failure mode this skill exists to prevent.

## Maintaining

- Update facts in place when they change; delete facts that turn out wrong. A stale memory is worse than none.
- If the user says "forget that", remove it entirely — don't strike it through or archive it.
- Anything sensitive (finances, health, other people's private details) gets stored only if the user explicitly asks, and gets flagged in the note as explicitly-requested.
