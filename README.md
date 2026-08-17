# copywriting

Ask an agent for a landing page and you get something fluent and forgettable. It can recite
"cut the adverbs" on request, so the gap isn't knowledge. At generation time it has no model
of who is reading and what they already believe, so it writes to the average of its training
data. The average of the internet is bad copy.

This [Agent Skill](https://agentskills.io) makes it diagnose the reader before it drafts.

Two questions, both answered before a word gets written. **Who is reading, and what do they
already believe?** A reader who doesn't yet know they have a problem needs a different opening
than one comparing three vendors — five states, five different leads. The default failure is
writing solution-aware copy for a problem-aware reader, which is also the modal register of
internet marketing and therefore the center of the training distribution.

**And how many competing claims has this market already heard?** In a saturated category a
bigger promise is dead on arrival. What's left is mechanism or identity.

Only then does it draft. A banned-vocabulary list and a specificity rule constrain the draft
itself. The editing pass does most of the real work.

## Why these rules

Four findings shaped the method, and each one changed something specific in the files.

A model cannot tell you which copy will win. Asked to pick the winner of 17,681 real Upworthy
headline tests, GPT-4 was right 37.85% of the time; marketers managed 52%. Coin-flip noise. So
the skill enforces gates that are checkable — swap test, specificity, falsifiability — and
leaves winner-picking to a live test.

Generic output is a training artifact, not a knowledge gap. RLHF pushes a model toward the most
typical phrasing, which is why a list of ten headlines reads like one headline written ten
times. The fix is to generate a distribution with explicit probabilities and keep the
low-probability tail (arXiv:2510.01171).

The audience penalty attaches to *detecting* AI, not to authorship — roughly 21 points of
preference lost when readers spot it. That is what the machine-tells pass is for.

Drafts are gated on voice-of-customer input because LLM prose measurably lacks content words,
evidence, and stated certainty. Those are the exact deficits direct response cannot afford, and
the only source of the missing material is the customer.

## When it loads

Anything meant to persuade someone to act: landing pages, headlines, hero sections, CTAs,
value props, email subject lines and sequences, ad copy, sales letters, product descriptions,
taglines, About pages. Also when you ask it to review, tighten, or rewrite existing copy — or
when a draft reads as generic or machine-written and you want to know why.

Not for technical documentation. Direct-response structure makes a README or an error message
worse, and the skill says so.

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

It's plain Markdown against the open [Agent Skills
specification](https://agentskills.io/specification), so it runs in Claude Code, Codex, Cursor,
Gemini CLI, OpenCode, Goose, Copilot, Amp, and anything else that reads `SKILL.md`. Nothing in
the skill body is tied to a specific vendor, model, or harness.

**Pointing an agent at this repo?** Hand it the link. It should read [AGENTS.md](AGENTS.md),
which covers installing the skill, using it without installing, and editing it without
breaking it.

## Layout

A 200-line `SKILL.md` carries the procedure. Eight reference files hold the detail, and each
pointer in `SKILL.md` says *when* to load the file rather than just naming it — so the agent
pulls `headlines.md` when it's scoring a headline and not before.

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

## Sources

Distilled from the direct-response canon — Ogilvy, Schwartz, Hopkins, Sugarman, Caples,
Halbert, and Cialdini. These are practitioner heuristics from a field with unusually good
feedback: mail-order and direct mail reported revenue per variant, so the rules that survived
did so because someone counted. They are still heuristics, not settled science, and the effect
sizes are mostly historical and mostly uncontrolled.

Two known caveats, both flagged in the files themselves:

- Schwartz's *Breakthrough Advertising* is out of print and most circulating versions are
  secondary retellings that drift on the market-sophistication stages. The awareness model is
  reported consistently; the five-stage sophistication ladder is the common reading rather
  than verified primary text.
- Figures like Ogilvy's "five times as many people read the headline" and Caples' 20x
  variation come from mid-century print testing. Directionally reliable, not precise.

The skill has no evals. Nothing here has been measured against a baseline, so treat it as a
considered opinion rather than a demonstrated improvement.

## Provenance

Written in January 2026 as a standalone direct-response manifesto, then restructured into the
Agent Skills format in August 2026.

## License

MIT — see [LICENSE](LICENSE).
