# Changelog

## 1.1 — August 2026

Two waves of changes since 1.0: research-driven method upgrades, and the machine-tells
integration.

### Method

- **Blocking inputs (§0).** Voice-of-customer material and a claim inventory now gate drafting.
  If either is missing, the skill stops and asks. A user can waive the requirement, in which
  case every unverified claim ships with a visible placeholder (`[VERIFY]`, `[ADD PROOF]`,
  `[testimonial needed]`) and the placeholder list is delivered with the draft.
- **Voice-of-customer injection pass.** A mandatory second editing pass that rewrites the
  highest-leverage lines in literal customer language, each with a source note back to the
  verbatim it came from. Procedure and the fabrication rules are in `references/editing.md`.
- **Verbalized Sampling for headlines and hooks.** Candidate generation now produces 8–10
  variants tagged with the estimated probability a typical copywriter would write them, and
  keeps the low-probability tail rather than filtering to the most confident-sounding ones
  (arXiv:2510.01171). `references/headlines.md`, with `references/formulas.md` pointing at it
  for hooks.
- **Pass/fail gates replace judgment scoring.** Swap test, specificity, falsifiability, and a
  structural-tell scan, run last on the final text. Rationale: LLM-as-judge quality scoring
  picks real A/B winners at roughly coin-flip rates, so the skill enforces what can be
  mechanically checked and leaves winner-picking to live testing. The 3-question score is
  demoted to post-gate triage.

### Machine tells

- **`references/machine-tells.md`** added: cadence uniformity as the strongest current tell,
  the structural-tell tables, sentence and register constructions, the pre-publish artifact
  greps, and a don't-overcorrect section.
- **Wired into the gates.** The structural-tell gate in `references/editing.md` carries the
  high-frequency subset and defers to `machine-tells.md` for the full catalog; the pre-publish
  checklist gained the artifact grep. `SKILL.md` gained a load-conditions row, a rhythm/cadence
  editing step, and a pointer from the banned-vocabulary section.
- **Three patterns added to the catalog:** false agency ("the decision emerged"), process
  narration (copy that narrates the drafting or build session), and the contrast-negation
  formula ("It's not X. It's Y.").

## 1.0 — August 2026

Initial release. Direct-response method as an Agent Skill: awareness and sophistication
diagnosis, structure selection, drafting rules, and an editing protocol, with seven reference
files loaded on demand.
