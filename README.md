# copywriting

A direct-response copywriting [Agent Skill](https://agentskills.io) — writes and critiques
marketing copy using principles that were measured rather than asserted.

Follows the open Agent Skills specification, so it works in any compatible client: Claude
Code, Codex, Cursor, Gemini CLI, OpenCode, Goose, Copilot, Amp, and others. Nothing in the
skill body is tied to a specific vendor, model, or harness.

**Using an agent?** Hand it this repo link and it should read
[AGENTS.md](AGENTS.md), which tells it how to install the skill or use it directly without
installing.

## Install

```bash
# into the current project, for whichever agents you have
npx skills add recursive-systems/copywriting

# global instead of project-local
npx skills add recursive-systems/copywriting -g

# target specific agents
npx skills add recursive-systems/copywriting -a claude-code -a codex

# see what's in here without installing
npx skills add recursive-systems/copywriting --list
```

`npx skills` ([vercel-labs/skills](https://github.com/vercel-labs/skills)) resolves each
agent's own config directory — `.claude/skills/`, `.agents/skills/`, `~/.codex/skills/` — and
symlinks a single canonical copy into each. Use `--copy` where symlinks aren't available.

Manual install works too — copy `skills/copywriting/` into your agent's skills directory.

## What it does

Loads when you're writing or reviewing anything meant to persuade someone to act: landing
pages, headlines, hero sections, CTAs, value props, email subject lines and sequences, ad
copy, sales letters, product descriptions, taglines, About pages.

The skill's core claim is that **copy fails structurally before it fails stylistically.** An
agent asked to write a landing page produces something fluent, grammatical, and forgettable —
not because it lacks copywriting knowledge, but because at generation time it has no model of
who is reading and what they already believe. It defaults to the mean of its training data,
and the mean of the internet is bad copy.

So the skill forces a diagnosis before a draft:

- **Reader awareness** — unaware, problem-aware, solution-aware, product-aware, most-aware.
  Each takes a different opening. The default failure is writing solution-aware copy for a
  problem-aware reader.
- **Market sophistication** — how many competing claims this audience has already heard. In a
  saturated market a bigger promise is dead on arrival; only mechanism or identity work.

Then it constrains the draft with a banned-vocabulary list, a specificity requirement, and an
editing pass that does the actual work.

## Layout

```
skills/copywriting/
├── SKILL.md                    # the operational skill — loaded on activation
└── references/                 # loaded on demand
    ├── awareness.md            # Schwartz awareness levels + market sophistication
    ├── formulas.md             # AIDA, PAS, slippery slide, hooks, story structures
    ├── headlines.md            # Caples' principles, 4 U's scoring, formulas
    ├── mechanics.md            # active voice, reading level, rhythm, specificity
    ├── psychology.md           # Cialdini's six, emotional trigger hierarchy
    ├── structure.md            # sales letter and landing page architecture
    ├── machine-tells.md        # structural AI tells — cadence uniformity, artifacts
    └── editing.md              # "So What?" test, cut-by-50%, pre-publish checklist
```

Progressive disclosure: the agent loads `SKILL.md` when a task matches, and pulls a reference
file only when it needs the reasoning or the detail behind a rule.

## Sources

Distilled from the direct-response canon — Ogilvy, Schwartz, Hopkins, Sugarman, Caples,
Halbert, and Cialdini. These are practitioner heuristics from a field with unusually good
feedback (mail-order and direct mail reported revenue per variant), but they are heuristics,
not settled science. Effect sizes are mostly historical and mostly uncontrolled.

Two known caveats, both flagged in the files themselves:

- Schwartz's *Breakthrough Advertising* is out of print and most circulating versions are
  secondary retellings that drift on the market-sophistication stages. The awareness model is
  reported consistently; the five-stage sophistication ladder is the common reading rather
  than verified primary text.
- Figures like Ogilvy's "five times as many people read the headline" and Caples' 20x
  variation come from mid-century print testing. Directionally reliable, not precise.

## Provenance

Originally written in January 2026 as a standalone manifesto, then restructured into the Agent
Skills format.

## License

MIT — see [LICENSE](LICENSE).
