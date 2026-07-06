---
name: handoff
description: Compact the current conversation into a handoff note so a future session (or a future you) can pick the thread back up.
argument-hint: "what the next session will focus on"
disable-model-invocation: true
---

Write a short handoff note summarizing the current conversation, and save it as a new note in the vault (title-cased, e.g. `Handoff — Trip Planning.md`), linked from `Index.md`.

- Summarize the state of things and the decisions made — don't just paste the transcript.
- Don't duplicate content that already lives elsewhere in the vault (journal entries, reading notes, plans) — link to it instead of re-writing it.
- Include a short "next steps" section, and note which skills (e.g. `daily-planning`, `research-and-reading`) the next session should reach for.
- Redact anything sensitive — account numbers, passwords, full addresses — before saving.
- If the user passed arguments describing what's next, tailor the note toward that instead of a generic summary.
