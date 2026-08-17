# Editing protocol

Drafting produces material. Editing produces copy. Budget accordingly — the second pass is
worth more than the first.

Editing runs in two passes and ends at a set of gates:

1. **Structural pass** — so-what, cut 50%, delete the first sentence, count specifics
2. **Voice-of-customer pass** — force real customer language into the highest-leverage lines
3. **Gates** — mechanical pass/fail checks, run last, on the final text

## The "So What?" test

After every claim, ask "so what?" until you hit emotional bedrock.

> "Our software has AI." → *So what?*
> "It writes your emails for you." → *So what?*
> "You save two hours a day." → *So what?*
> "You can leave work on time." → *So what?*
> **"You'll make it to dinner with your kids."** ← bedrock

The final answer is usually your real headline. Then work backward: lead with the emotional
benefit, support it with the features that make it credible.

**Bedrock test:** you've hit it when the next "so what?" sounds absurd to ask. If you can
still ask it sincerely, keep going.

## Halbert's cooling rule

Draft → **wait 24 hours minimum** → edit. Fresh eyes catch what tired eyes can't.

When there isn't 24 hours, substitute a context switch: work on something unrelated, then come
back. The point is to stop holding the intended meaning in your head, so you can see what's
actually on the page.

## The read-aloud test

If you stumble reading it, readers will stumble reading it.

Halbert's version: *"If it doesn't sound like talking, rewrite."* Copy should sound like one
person explaining something to one other person. Anything that would make someone cringe at a
kitchen table gets rewritten.

This is the highest-yield single test in this document. Most bad copy is inaudible to its
author until spoken.

## Cut by 50%

1. Finish the first draft
2. **Cut 50% of the words** — aggressively, without deliberating
3. Evaluate: is anything essential now missing?
4. Add back **only** what's necessary
5. Cut another 10–20%

**Cut:** redundant phrases ("in order to" → "to"), unnecessary adjectives, passive
constructions, throat-clearing openings ("I think that…", "In this article we'll…"), hedge
words (*very*, *really*, *just*, *quite*), duplicated points, transitions that restate the
previous sentence.

**Keep:** benefit statements, proof, specific details, emotional language, story, and
objection-handling.

The step-2 aggression matters. Deliberating over each cut reconstructs the original draft;
cutting first and restoring second produces a genuinely different, shorter piece.

## Delete the first sentence

Then read it again. Is the piece better?

Usually yes — first sentences are where writers warm up. Ship the version without it. The
same test often works on the first paragraph, and occasionally on the first section.

## Count the specifics

Zero numbers, names, or concrete nouns means you wrote a mood, not copy. Go back to
[`mechanics.md`](mechanics.md) and replace vague claims with real ones — using only numbers
you actually have.

## Grep against the banned list

Every hit is a **rewrite, not a synonym swap.** Replacing "unlock" with "unleash" changes
nothing; the problem is that the sentence is making a vague claim, and the vague verb is a
symptom.

## Second pass: voice-of-customer injection

Mandatory after the structural draft is clean. Skipping it is the difference between competent
copy and copy that sounds like it came from inside the market.

The structural pass optimizes the argument. This pass replaces your vocabulary with theirs.
It is the fix for the measured deficits of machine prose — fewer content words, less evidence,
lower stated certainty — and it's where Copyhackers' message mining, Sam Woods' verbatim work,
and the "Research" gate of Stefan Georgi's RMBC independently converge.

**Procedure.** Take the highest-leverage lines only. Rewriting everything dilutes the effect
and produces a pastiche.

| Line | What to pull from the VoC corpus |
|---|---|
| **Headline** | The phrase customers use for the outcome, not your name for it |
| **Opening** | The situation they describe when asked what made them look for a solution |
| **Key benefit lines** | Their words for the result, including the unflattering ones |
| **Objection handling** | The doubts they actually stated, quoted at their level of bluntness |

For each rewritten line, keep a source note: which verbatim it came from, and where that
verbatim lives (review ID, ticket number, transcript timestamp). Deliver these notes with the
draft. A line with no traceable source did not get the treatment — mark it and say so.

**Rules, in order of how bad it is to break them:**

1. **Never fabricate a verbatim.** Not to illustrate, not as a placeholder, not "roughly what a
   customer would say." A synthesized quote presented as a customer quote is a false claim in
   published material, and it is indistinguishable from the real thing to everyone but you.
2. **Never present synthesized or AI-generated language as a customer's words.** Including your
   own composite of three real reviews. Composites are fine as *your* prose, never in quotes.
3. **Quote a named or identifiable customer only with permission.** Reviews are public; support
   emails and interview transcripts are not.
4. **Steal vocabulary and emotional framing freely.** That's the point. Their nouns, their
   verbs, their comparisons, their level of intensity — used in your own sentences, unattributed
   and unquoted, is exactly the intended use of a VoC corpus.

**Before/after, from a real review line ("I stopped trusting the numbers, so I rebuilt the
report by hand every Monday"):**

> Before: "Gain confidence in your reporting workflow."
> After: "Stop rebuilding the Monday report by hand because you don't trust the numbers."

## Gates

Run these last, on the final text. Each is pass/fail. There is no partial credit and no
"reads well enough" — a gate failure is a rewrite.

Why gates rather than a quality score: LLM-as-judge scoring of marketing copy performs at
roughly coin-flip level against real A/B outcomes. Judging your own draft "compelling" carries
no information. So this skill enforces only what can be mechanically checked, and leaves
winner-picking to live testing.

### 1. Swap test

**Could a direct competitor run this sentence unchanged under their logo?** If yes, it fails —
however clean it reads. Sentences that survive a logo swap are describing the category, not the
product, and the reader has already read them elsewhere.

Apply per sentence to the headline, subhead, opening, and every benefit line. Body connective
tissue is exempt.

### 2. Specificity gate

**Every claim carries a number, name, timeframe, or mechanism.** Nothing else counts.

| Fails | Passes |
|---|---|
| "Trusted by thousands" | "2,847 teams" |
| "Fast setup" | "Live in under 20 minutes" |
| "Enterprise-grade security" | "SOC 2 Type II, audited by Prescient, March 2025" |
| "Works with your stack" | "Reads directly from Postgres — no ETL step" |

A pass requires the specific to be true per the claim inventory. If it isn't in the inventory,
it's not a pass, it's a fabrication with better grammar. Under a waiver, write `[VERIFY]`.

### 3. Falsifiability test

**A claim whose opposite is absurd is not a claim.** "We care about quality," "built for modern
teams," "we put customers first" — no company asserts the negation, so the words do no work.

The check: *would a competitor genuinely refuse to make this claim?* If any of them could say
it without lying, you haven't differentiated. "We answer support tickets in under 4 minutes,
median" is a real claim, because most competitors would refuse to publish it.

### 4. Structural-tell scan

Machine-written tells. Fix on sight, no exceptions:

| Tell | Example | Fix |
|---|---|---|
| **False agency** | "The data tells us…", "the decision emerged", "the design wanted to be…" | Name the actor. Someone decided. |
| **Process narration** | Copy that narrates the drafting or build session, or addresses the reader as if they watched the project happen | Delete it. The reader arrived at the page cold. |
| **Contrast negation** | "It's not X. It's Y." / "It's not just a tool — it's a philosophy." | State Y. The negated half is filler. |
| **Stat-bomb opener** | Opening on a statistic the reader didn't ask for, usually with a percent sign | Open on the reader's situation. |
| **Uniform sentence length** | Every sentence 15–20 words, no shorts | Break the pattern. See rhythm in [`mechanics.md`](mechanics.md). |

The contrast-negation formula is worth singling out: it's the single most reliable signature of
LLM copy, and it survives the banned-vocabulary grep because none of the individual words are
on any list.

The table above is the high-frequency subset. [`machine-tells.md`](machine-tells.md) holds the
full catalog — cadence, structural, sentence-level and register tells — plus the artifact greps
to run before publish.

## Pre-publish checklist

Structural — fix these first:

- [ ] **Awareness match** — does the lead meet the reader where they actually are?
- [ ] **One reader** — written to one specific person, using "you"?
- [ ] **Big idea** — is there one memorable, differentiating concept?
- [ ] **Offer clarity** — is what they get, and what it costs, unambiguous?

Attention:

- [ ] **Headline** — clear benefit or genuine curiosity? Scores 12+ on the 4 U's?
- [ ] **Hook** — does it stop the scroll in the first three seconds?
- [ ] **Slippery slide** — does each sentence compel the next?

Persuasion:

- [ ] **Benefits over features** — every feature chained to a reader outcome?
- [ ] **Specificity** — vague claims replaced with concrete, real details?
- [ ] **Proof** — claims backed with evidence you actually have?
- [ ] **Objections** — main concerns preemptively answered, in frequency order?
- [ ] **Emotional trigger** — what feeling does this evoke? Strong enough?

Gates — pass/fail, no partial credit:

- [ ] **VoC pass run** — headline, opening, benefit lines, objections rewritten from real
      customer language, each with a source note?
- [ ] **No fabricated verbatims** — every quoted line traces to a real source, with permission?
- [ ] **Swap test** — no sentence a competitor could run unchanged?
- [ ] **Specificity** — every claim has a number, name, timeframe, or mechanism, and every
      specific traces to the claim inventory (or carries `[VERIFY]`)?
- [ ] **Falsifiability** — no claim whose opposite is absurd?
- [ ] **Structural tells** — no false agency, process narration, "It's not X. It's Y.",
      stat-bomb opener, or uniform sentence length?
- [ ] **Artifact grep** — no citation debris, `utm_source=chatgpt.com`, or unfilled
      placeholders? Full list in [`machine-tells.md`](machine-tells.md).

Mechanics:

- [ ] **CTA** — is the next action unmistakable, and phrased as value?
- [ ] **Scarcity** — real, and explained?
- [ ] **Read aloud** — sounds natural spoken?
- [ ] **Cut fat** — can you remove another 20% without losing meaning?
- [ ] **Mobile** — does it hold up on the smallest screen?

## Scoring a finished piece

Coarse triage only, and it runs *after* the gates — it diagnoses which kind of problem a piece
has, and it never certifies that a piece is good. Judged quality doesn't predict response; the
gates and a live test do.

Three binary questions. Most copy scores 1 of 3.

| Dimension | Question |
|---|---|
| **Impact** | Would this get noticed at all? |
| **Communication** | Is it clear what this is? |
| **Persuasion** | Is there a reason to act? |

A piece scoring 3/3 is rare and worth studying. A piece scoring 0/3 usually has a structural
problem, not a writing problem — go back to [`awareness.md`](awareness.md).
