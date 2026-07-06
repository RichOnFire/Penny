---
name: daily-planning
description: Capture tasks, plan the day or week, and run a lightweight review. Use when the user wants to figure out what to do today, dump a list of todos, or reflect on the week just gone.
argument-hint: "today | this week | review"
disable-model-invocation: true
---

Run one of three modes depending on what the user asks for. If it's ambiguous, ask which one before doing anything.

## Capture

When the user dumps loose todos or ideas:

1. Write each item as its own line under today's entry in `vault/Journal Index.md` (create the daily entry note if it doesn't exist yet, named `YYYY-MM-DD.md`, and link it from `Journal Index.md`).
2. Don't editorialize or reorder — capture first, triage later.

## Plan today / this week

1. Read the last 2-3 daily/weekly notes for open items that never got closed out.
2. Ask the user to name the 1-3 things that actually matter today (or this week) — resist letting the list grow past that without pushback.
3. Write the plan into today's (or this week's) note as a short checklist.
4. Carry over anything explicitly deferred; drop anything the user says to abandon rather than silently re-listing it forever.

## Weekly review

1. Read every daily note from the past 7 days.
2. Summarize: what got done, what's still open, what got dropped.
3. Ask the user one question: what's the single most important thing for next week?
4. Write the summary + answer into a new `Weekly Review — YYYY-MM-DD.md` note, linked from `Journal Index.md`.
