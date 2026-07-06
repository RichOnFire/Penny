# Penny

Personal assistant skills for Ricardo, structured after [mattpocock/skills](https://github.com/mattpocock/skills).

## Layout

- `vault/` — Obsidian vault. Flat structure, `[[wikilinks]]` instead of folders, title-case note names. Start from `vault/Index.md`.
- `skills/personal/` — life-admin skills tied to this setup (notes, planning, research, admin).
- `skills/productivity/` — domain-agnostic workflow skills (grilling, handoff, teaching).
- `.claude/agents/` — personality subagents (Penny's pack: `penny`, `scout`, `grumble`). Personas stay in agent files; skills stay personality-neutral.
- `.claude-plugin/plugin.json` — the installable list of skills, for use with the `skills.sh` installer or by symlinking into `~/.claude/skills`.

## Conventions

- Every `SKILL.md` uses frontmatter: `name`, `description`, optional `argument-hint`, and `disable-model-invocation: true` for skills that should only run when explicitly invoked (e.g. `/daily-planning`) rather than reached for automatically.
- New skills go under `skills/personal/` unless they're genuinely domain-agnostic, in which case they go under `skills/productivity/` — and either way, add the path to `.claude-plugin/plugin.json` and to that bucket's `README.md`.
- Skills should read/write the vault rather than duplicating state elsewhere.
- Durable facts about Ricardo live in memory notes (`vault/Memory Index.md` and what it links to, kept by the `memory` skill) — check them before asking the user something they've likely already answered.
