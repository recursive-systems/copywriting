---
name: copywriting
description: "Use when writing or critiquing anything meant to persuade someone to act — landing pages, headlines, hero sections, CTAs, value propositions, taglines, email subject lines and sequences, ad copy, sales letters, product descriptions, App Store listings, or About pages. Also use when asked to review, tighten, punch up, or rewrite existing marketing copy, or when a draft reads as generic, boastful, or machine-written — even if the user never says 'copywriting' or 'marketing'. Applies direct-response method: diagnose reader awareness and market sophistication before drafting, pick an AIDA or PAS structure, score headlines, and run a specificity-first editing pass. Not for technical documentation, API references, or internal engineering writing."
license: MIT
metadata:
  author: recursive-systems
  version: "1.1"
---

# Copywriting

Direct-response copywriting is the one branch of marketing with a century of measured
feedback behind it — mail-order, print, and digital all reported revenue per variant. The
rules below are the parts that survived that testing.

Treat them as guardrails, not creative constraints. Every one of them is breakable with a
reason you can state out loud.

## Order of operations

Copy fails structurally before it fails stylistically. Polishing sentences in a piece aimed at
the wrong reader is wasted work, so do these in order:

0. **Gather the blocking inputs** (§0) — voice-of-customer material and a claim inventory.
   Missing either, stop and ask.
1. **Diagnose the reader** (§1) — awareness level and market sophistication
2. **Pick the structure** (§2) — which formula, how long
3. **Draft** — fast, long, ugly
4. **Edit** (§4) — this is where the quality comes from

## 0. Blocking inputs

Two inputs gate everything downstream. Every credible practitioner workflow front-loads them,
and the named failure mode of naive LLM copy is drafting without them: fluent prose assembled
from imagination, with invented specifics filling the slots where evidence belongs.

| Input | What counts | Why it blocks |
|---|---|---|
| **Voice of customer** | Real customer quotes, reviews, support emails, sales-call notes, interview transcripts, survey free-text, a mined VoC corpus file | The reader's own words are the raw material. They cannot be recalled or inferred — only collected. |
| **Claim inventory** | A list of verifiably true product facts: numbers, outcomes, named customers, pricing, guarantees, dates, integrations | Every specific claim in the finished copy has to trace back to a line in it. |

**If either is missing, STOP and ask the user for it before drafting.** Name what you need and
the cheapest place to get it (their review page, the last 20 support tickets, a spreadsheet of
metrics). Don't draft first and ask after — a draft anchors both of you to whatever you made up.

**Waiver.** If the user says to proceed without, you may. The condition: every claim written
under the waiver ships with a visible placeholder in the copy itself — `[VERIFY]`,
`[ADD PROOF]`, `[testimonial needed]` — never a plausible invention, and never a real-looking
number you'd have to walk back. Deliver the list of placeholders alongside the draft so the
user knows exactly what they owe. Prose that reads finished but isn't verified is the one
output this skill will not produce silently.

## 1. Diagnose before drafting

**Who is reading, and what do they already believe?** Pick one level. Mismatching it is the
single most common failure, and it cannot be fixed by better sentences.

| Level | Their state | Your lead |
|---|---|---|
| **Unaware** | Doesn't know they have a problem | Story or identity. Naming the product early kills it. |
| **Problem-aware** | Feels the pain, doesn't know solutions exist | Crystallize the problem — better than they could themselves |
| **Solution-aware** | Knows the category, hasn't picked | Lead with promise, then reveal **mechanism** |
| **Product-aware** | Knows you, not convinced | Differentiation, proof, objection-handling |
| **Most-aware** | Ready to buy | The offer. Price, deadline, deal. Nothing else. |

Cold traffic is usually problem-aware or unaware. Warm traffic is solution- or product-aware.
Returning customers are most-aware.

**The default failure is writing solution-aware copy for a problem-aware reader.** It answers
a question the reader hasn't asked yet. It is also the modal register of internet marketing,
and therefore the modal LLM output — expect to have to correct for it deliberately.

**How many competing claims has this market already heard?** First-to-market can say "Lose
Weight." Fifth-to-market cannot — a bigger promise is dead on arrival. What's left is
**mechanism** (why this works) or **identity** (who this is for).

If you can't infer either from context, state the assumption you're writing under in one
line. Don't silently default.

**Load [`references/awareness.md`](references/awareness.md)** when you can't confidently place the
reader on the table above, when the market is crowded enough that the sophistication ladder
matters, or when the user pushes back on your diagnosis.

## 2. Pick a structure

| Situation | Approach |
|---|---|
| Cold traffic, unaware | Story lead + PAS + long form |
| Problem-aware, skeptical | PAS + long form + heavy proof |
| Solution-aware, crowded market | Mechanism lead + AIDA |
| Product-aware, needs a push | Direct lead + short form + urgency |
| Landing page | AIDA + slippery-slide mechanics |
| Email sequence | PAS (1–2) → AIDA (3–4) → direct (5) |

**PAS beats AIDA when pain drives the purchase. AIDA wins when aspiration does.**

Length follows price and temperature, not taste: above ~$100, complex, cold, or skeptical →
long. Warm, cheap, or already-educated → short. Long copy must still work for skimmers —
subheads read alone should tell the whole story.

**Load [`references/formulas.md`](references/formulas.md)** when you're writing long-form (a sales
page, a full landing page, a sequence), when you need the beat-by-beat proportions of AIDA or
PAS, or when the piece needs a hook and the obvious ones feel stale.

## 3. Rules that change the output most

1. **You cannot create desire, only channel it.** Find the conversation already happening in
   the reader's head and enter it. Never manufacture a want that isn't there.
2. **Sell the outcome, not the capability.** Not `a better toothbrush` → `a brighter smile`.
3. **Specificity is credibility.** "1,237 customers" beats "thousands." A specific claim is
   either true or a lie, and readers don't expect liars to be that precise. Vague claims are
   free to produce, carry no information, and get discounted accordingly.
4. **Every sentence exists to get the next one read.** Especially the first. If it isn't
   read, nothing else is. Keep it short — under 8 words is a good opening constraint.
5. **Write to one person.** Second person, contractions, conjunctions to open sentences. Use
   "you" far more than "we." Grammar rules are breakable; sounding human isn't optional.
6. **Cut words.** Ogilvy's rule of thumb: you get $100 for every word removed from a headline.
7. **Kill adjectives and adverbs.** Vague, and they try too hard. Strong nouns and verbs.
8. **More periods, fewer commas.** Average 14–17 words per sentence, max ~25.
9. **Active voice, ~90% of the time.** "You're wasting money on…" not "Money is being wasted."
10. **Emotion first, logic second.** People buy on feeling and justify with proof. Open with
    the feeling; close with the evidence.
11. **CTAs amplify value, not action.** Not `Sign up now` → `Create your website`.
12. **Don't exaggerate.** An honest line reads warmer than an inflated one, and it survives
    contact with the product.
13. **The offer and the audience beat the copy.** A starving crowd with a mediocre offer
    outperforms brilliant copy aimed at the wrong people. Validate both before polishing prose.

Load these only when the specific situation calls for them:

| Load | When |
|---|---|
| [`references/mechanics.md`](references/mechanics.md) | Translating abstract benefits into concrete images, or a draft is technically clean but flat |
| [`references/psychology.md`](references/psychology.md) | Adding proof, urgency, or authority — **and before writing any scarcity or testimonial claim** |
| [`references/headlines.md`](references/headlines.md) | Writing or scoring a headline, subhead, or subject line — **and before generating any batch of candidates** |
| [`references/structure.md`](references/structure.md) | Laying out a full page or letter, ordering objections, or planning an email sequence |
| [`references/machine-tells.md`](references/machine-tells.md) | **Before delivering any draft you wrote**, or when asked why copy reads as generic or AI-written |

## 4. The editing pass

This is where copy gets good. Run every item.

1. **Read it aloud.** If you stumble, readers will. If it doesn't sound like talking, rewrite.
2. **Run the "So What?" test** on every claim until you hit emotional bedrock. The final
   answer is usually your real headline. (`AI-powered` → so what? → `writes your emails` → so
   what? → `you leave at 5` → so what? → `you make it to dinner with your kids`.)
3. **Cut 50%.** Then check what's actually missing, add back only that, cut another 10–20%.
   Delete: "in order to," hedges (`very`, `really`, `just`), throat-clearing openings,
   duplicate points. Keep: benefits, proof, specifics, story, objection-handling.
4. **Delete the first sentence.** Is the piece better? Usually yes. Ship that version.
5. **Count specifics.** Zero numbers, names, or concrete nouns means you wrote a mood, not copy.
6. **Recheck the opening against §1.** Does it meet the reader where they actually are?
7. **Check the rhythm.** Count words per sentence across a paragraph. If they all land in the
   15–25 band, the cadence is flat — this is the strongest machine tell there is, and it
   survives every other edit on this list. Break it deliberately.

**Then run the second pass — voice-of-customer injection.** Mandatory, not optional polish. Go
back over the highest-leverage lines (headline, opening, key benefit lines, objection handling)
and force literal customer language in from the VoC material, noting which verbatim each
rewrite came from. Steal vocabulary and emotional framing; quote a named customer only with
permission; never fabricate a verbatim or present synthesized language as a customer quote.
This is the pass that repairs what LLM prose measurably lacks — content words, evidence,
stated certainty.

**Then run the gates.** Each is pass/fail, not a score: **swap test** (could a competitor run
this sentence unchanged?), **specificity** (number, name, timeframe, or mechanism in every
claim), **falsifiability** (would a competitor genuinely refuse to make this claim?),
**structural-tell scan** (false agency, process narration, "It's not X. It's Y.", stat-bomb
openers, the flat cadence from step 7 — full catalog in
[`references/machine-tells.md`](references/machine-tells.md)). LLM-as-judge quality scoring
performs at coin-flip level against real A/B outcomes, so enforce what can be checked and leave
winner-picking to testing.

**Load [`references/editing.md`](references/editing.md)** before delivering anything longer than a
few lines — it holds the full protocol, the two-pass VoC procedure, the gate definitions, and
the pre-publish checklist.

## Gotchas

Corrections to mistakes that get made by default. These are the highest-value lines in this
skill.

- **You will drift toward solution-aware copy.** It's the modal register of internet
  marketing and therefore the center of the training distribution. Re-read your opening
  against §1 specifically looking for this, every time.
- **Never invent a number to satisfy rule 3.** The specificity rule creates strong pressure
  to produce "1,237 customers" when you have no such figure. Fabricating it is worse than the
  vague version — it's a false claim in published material. If you don't have real numbers,
  ask for them or write around the gap, and say which you did.
- **Same for testimonials, logos, and credentials.** If they weren't supplied, you have no
  social proof. Write the slot and mark it `[testimonial needed]`.
- **"Cut 50%" means delete, not compress.** Rewriting sentences shorter reconstructs the
  original draft at a lower word count. Delete whole sentences first, then see what's missing.
- **The banned list is about the claim, not the word.** Swapping "unlock" for "unleash"
  changes nothing. The verb is vague because the underlying claim is vague — fix the claim.
- **Don't apply this skill to technical writing.** READMEs, API docs, error messages, and
  changelogs want clarity and completeness, not persuasion. A PAS-structured error message is
  a bad error message.
- **Ask before inventing the offer.** If price, guarantee, or deadline weren't given, don't
  fill them in with plausible-sounding defaults. They're business decisions.

## Banned vocabulary

These mark copy as machine-written. No exceptions without a stated reason:

> unlock, unleash, empower, supercharge, elevate, seamless, seamlessly, effortless,
> revolutionary, cutting-edge, game-changing, robust, leverage (as a verb), streamline,
> transform your…, take your X to the next level, in today's fast-paced world, whether you're
> a X or a Y, it's not just X — it's Y, imagine a world where

Also banned: the em-dash-and-restate flourish ("It's not a tool — it's a philosophy"), and
opening on a rhetorical question you immediately answer.

Every hit is a rewrite, not a synonym swap.

Word-level bans only catch the surface. The structural tells — flat cadence, compulsive
triads, `**Bold:**` bullet openers, copula avoidance, `-ing` tails, Title Case Headings — are
the stronger signal now and survive any find-and-replace. They live in
[`references/machine-tells.md`](references/machine-tells.md), along with the artifacts worth
grepping for before publish (curly quotes, `utm_source=chatgpt.com`, citation debris,
unfilled placeholders).

## Ethics

Scarcity must be real. Fake countdown timers and invented limits destroy trust and can
violate FTC rules. Same for proof — real testimonials, real numbers, real credentials.
Agitation is legitimate when you're clarifying a pain the reader already has; it stops being
legitimate when you're inventing one.

If you don't have voice-of-customer language, say so. Inventing quotes is worse than writing
plainly.

## When critiquing rather than writing

Lead with the structural verdict (§1 — is this aimed at the right reader?) before any style
note. Style feedback on structurally-wrong copy is wasted.

Then: quote the specific line, say what it costs, give the rewrite. Score it if useful —
**Impact** (would this get noticed?), **Communication** (is it clear what this is?),
**Persuasion** (is there a reason to act?). Most copy scores 1 of 3.

Never say "consider making this more engaging."
