# AGENTS.md

Instructions for an AI agent pointed at this repository.

## What this repo is

One [Agent Skill](https://agentskills.io): `copywriting`. It teaches direct-response
copywriting — how to write and critique prose meant to persuade someone to act.

The skill lives at [`skills/copywriting/`](skills/copywriting/). Nothing else in this repo is
required to use it.

## If you were given this link and asked to use the skill

Read [`skills/copywriting/SKILL.md`](skills/copywriting/SKILL.md) and follow it. That file is
the whole procedure. It will tell you which files in
[`skills/copywriting/references/`](skills/copywriting/references/) to load and when — load them
on demand, not up front.

You do not need to install anything to do this.

## If you were asked to install it

```bash
npx skills add recursive-systems/copywriting        # project-local
npx skills add recursive-systems/copywriting -g     # global
```

`npx skills` ([vercel-labs/skills](https://github.com/vercel-labs/skills)) detects which agents
are present, resolves each one's skills directory (`.claude/skills/`, `.agents/skills/`,
`~/.codex/skills/`, …), and symlinks a single canonical copy into each. Add `--copy` where
symlinks aren't available, or `-a claude-code -a codex` to target specific agents.

Manual install: copy `skills/copywriting/` into the agent's skills directory.

Verify with `npx skills add recursive-systems/copywriting --list` — it should print the
`copywriting` skill. If it prints "No skills found," the frontmatter is malformed; see
[Editing this skill](#editing-this-skill).

## Layout

```
skills/copywriting/
├── SKILL.md          # the procedure — loaded when the skill activates
└── references/       # loaded individually, on demand
    ├── awareness.md      # reader awareness levels, market sophistication
    ├── formulas.md       # AIDA, PAS, slippery slide, hooks, story structures
    ├── headlines.md      # Caples' principles, 4 U's scoring, formulas
    ├── mechanics.md      # active voice, reading level, rhythm, specificity
    ├── psychology.md     # Cialdini's six, emotional trigger hierarchy
    ├── structure.md      # sales letter and landing page architecture
    ├── machine-tells.md  # structural AI tells, artifacts to grep before publish
    └── editing.md        # "So What?" test, cut-by-50%, pre-publish checklist
```

## Editing this skill

Follow the [Agent Skills specification](https://agentskills.io/specification) and the
[authoring best practices](https://agentskills.io/skill-creation/best-practices).

Constraints that will silently break the skill if violated:

- **`name` must stay `copywriting`** and must match the directory name exactly, or no client
  will load it.
- **`description` must parse as YAML.** It is deliberately double-quoted — it contains commas,
  em-dashes, and apostrophes, and an unquoted scalar containing `: ` is a parse error that
  makes the skill vanish with no warning beyond a "skipped" line. Keep the quotes.
- **`description` max 1024 characters.** It runs long already; check after editing.
- **Keep `SKILL.md` under 500 lines / ~5,000 tokens.** It loads in full on activation. New
  detail belongs in `references/`.
- **Every reference pointer must say *when* to load the file**, not just that it exists. That
  is what makes progressive disclosure work.
- **Keep reference links one level deep** from `SKILL.md`.

After any frontmatter change, re-verify with:

```bash
npx skills add ./ --list
```

Silence or "No skills found" means it's broken. This check is worth running before every
commit that touches frontmatter — a regex or eyeball pass will not catch a YAML error.

## Scope

This skill covers persuasive copy. It is explicitly **not** for technical documentation, API
references, error messages, changelogs, or internal engineering writing — applying
direct-response structure to those makes them worse. See the Gotchas section in `SKILL.md`.
