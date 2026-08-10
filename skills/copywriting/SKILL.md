---
name: copywriting
description: Write or critique direct-response marketing copy — landing pages, headlines, hero sections, CTAs, value propositions, email subject lines and sequences, ad copy, sales letters, product descriptions, taglines, and About pages. Applies tested direct-response principles from Ogilvy, Schwartz, Hopkins, Sugarman, Caples, Halbert, and Cialdini: reader-awareness diagnosis, market sophistication, AIDA/PAS structure, headline scoring, and a specificity-first editing pass. Use whenever producing prose meant to persuade someone to act, or when asked to review, tighten, rewrite, or critique existing marketing copy.
license: MIT
metadata:
  author: recursive-systems
  version: "1.0"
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

1. **Diagnose the reader** (§1) — awareness level and market sophistication
2. **Pick the structure** (§2) — which formula, how long
3. **Draft** — fast, long, ugly
4. **Edit** (§4) — this is where the quality comes from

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

Detail and the reasoning behind both models: [`references/awareness.md`](references/awareness.md)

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

Formulas, hook patterns, and story structures: [`references/formulas.md`](references/formulas.md)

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

Reading level, rhythm, sensory translation, and the specificity tables:
[`references/mechanics.md`](references/mechanics.md)

Cialdini's six principles and the emotional trigger hierarchy:
[`references/psychology.md`](references/psychology.md)

Headline rules, the 4 U's scoring system, and proven formulas:
[`references/headlines.md`](references/headlines.md)

Sales letter and landing page architecture:
[`references/structure.md`](references/structure.md)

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

Full editing protocol and the pre-publish checklist: [`references/editing.md`](references/editing.md)

## Banned vocabulary

These mark copy as machine-written. No exceptions without a stated reason:

> unlock, unleash, empower, supercharge, elevate, seamless, seamlessly, effortless,
> revolutionary, cutting-edge, game-changing, robust, leverage (as a verb), streamline,
> transform your…, take your X to the next level, in today's fast-paced world, whether you're
> a X or a Y, it's not just X — it's Y, imagine a world where

Also banned: the em-dash-and-restate flourish ("It's not a tool — it's a philosophy"), and
opening on a rhetorical question you immediately answer.

Every hit is a rewrite, not a synonym swap.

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
