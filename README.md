# Penny

A personal assistant built as Claude Code skills, structured after [mattpocock/skills](https://github.com/mattpocock/skills).

Where that repo is skills for real engineers, this is skills for a real life — notes, planning, research, and the recurring admin load — backed by an Obsidian vault instead of a codebase.

## Skills

### Personal

Life-admin skills tied to this setup.

- **[obsidian-vault](./skills/personal/obsidian-vault/SKILL.md)** — Search, create, and manage notes with wikilinks and index notes.
- **[memory](./skills/personal/memory/SKILL.md)** — Remember durable facts about Ricardo in structured vault notes, and recall them instead of re-asking.
- **[daily-planning](./skills/personal/daily-planning/SKILL.md)** — Capture todos, plan the day/week, run a weekly review.
- **[research-and-reading](./skills/personal/research-and-reading/SKILL.md)** — Investigate a topic or summarize an article/book, filed into the reading list.
- **[life-admin](./skills/personal/life-admin/SKILL.md)** — Turn the inbox/calendar/habits/finances load into a short actionable list.

### Productivity

Domain-agnostic workflow tools.

- **[grill-me](./skills/productivity/grill-me/SKILL.md)** — Get relentlessly interviewed about a plan or decision until every branch is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)** — Compact the current conversation into a handoff note for a future session.
- **[teach](./skills/productivity/teach/SKILL.md)** — Learn something new across multiple sessions, tracked as a stateful vault note.

## Agents

Personality-driven subagents in `.claude/agents/`, all members of Penny's extended pack:

- **[penny](./.claude/agents/penny.md)** — the pug herself: warm, loyal default persona for planning, vault work, and life admin.
- **[scout](./.claude/agents/scout.md)** — the research hound: follows every claim to its primary source and reports back with citations.
- **[grumble](./.claude/agents/grumble.md)** — the old bulldog next door: hand him a written plan and he returns the assumptions, hard questions, and failure modes.

## Setup

These skills assume:

- A vault at `vault/` (already scaffolded with `vault/Index.md`) — open it in Obsidian directly, or just let the skills read/write it as plain markdown.
- Most skills are invoked directly (e.g. `/daily-planning`, `/grill-me`) and marked `disable-model-invocation: true`, so they don't run without being asked. The exceptions are `obsidian-vault` and `memory`, which the model reaches for automatically — filing notes correctly and recalling known facts should never require an explicit command.

To install into a Claude Code project via the `skills.sh` installer:

```bash
npx skills@latest add <this-repo>
```

Or symlink `skills/*/*` into `~/.claude/skills` directly.
