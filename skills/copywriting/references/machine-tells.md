# Machine tells

The banned-vocabulary list in `SKILL.md` catches word-level tells. This file covers the
structural ones, which survive a find-and-replace pass and are now the stronger signal.

## The ranking has changed

Punctuation is a weak tell. Em dashes dominated the conversation because they're *visible*,
not because they're diagnostic — plenty of humans use them heavily, and as of late 2025 GPT
models suppress them on instruction, with the trend downward across all major models.
Meanwhile humans started avoiding them defensively, so the base rate fell on both sides.

**The strongest current tell is cadence uniformity.** Rhythm is harder to fake than
vocabulary and almost nobody edits for it.

**No single tell is diagnostic.** The working heuristic is clustering: three or more distinct
patterns inside a few hundred words. Treat one hit as noise; treat a cluster as a rewrite.

## Cadence uniformity — fix this first

The signature: every sentence lands in the 15–25 word band, every paragraph runs the same
length, every irregularity is sanded flat. It reads as competent and forgettable.

**How to check:** count the words in each sentence of a paragraph and look at the spread. If
the numbers cluster, the rhythm is flat regardless of how good the individual sentences are.

**The fix** is the rhythm work in [`mechanics.md`](mechanics.md) — deliberate long-short
variation, one-sentence paragraphs for emphasis, occasional fragments. A three-word sentence
after a thirty-word one is what makes prose sound like a person.

Related: **over-polishing.** The absence of any rough edge is itself a tell. Not license to
write badly — license to leave a sentence that works but isn't symmetrical.

## Structural tells

| Pattern | What it looks like | Fix |
|---|---|---|
| **Bold-header bullets** | Every item as `**Speed:** Speed improved by…` | Vary it, or write prose. Almost nobody hand-formats lists this way. |
| **Rule of three** | Compulsive triads — "challenges, innovations, and advancements" | Use two. Or four. Or one. |
| **Title Case Headings** | Every main word capitalized | Sentence case |
| **Header density** | Five-plus headings in a short piece | Cut to the structure the content actually has |
| **Emoji as decoration** | Emoji prefixing section heads or bullets | Delete |
| **Numbered-list inflation** | "7 reasons why…" when there are 3 | Say the real number |
| **Bare noun-phrase bullets** | Fragments that assert nothing | Every bullet makes a claim |
| **Process narration** | Copy that narrates the drafting or build session — "we started with X, then added Y" — or presupposes the reader watched the project happen. The tell is chronology. | Delete it. The reader arrived cold and wants the result, not the transcript. |
| **Contrast negation** | "It's not X. It's Y." / "Not because X. Because Y." — the reversal telegraphed a clause ahead | State Y. The negated half is filler, and none of its words are on any banned list. |

## Sentence constructions

Beyond the banned list, these are the recurring machine grammars:

- **Copula avoidance** — replacing "is" with *serves as, stands as, functions as, boasts,
  features, marks, presents*. Almost always, "is" was correct.
- **Superficial `-ing` tails** — "…highlighting its role," "…underscoring the shift,"
  "…ensuring compliance." Vague impact bolted to the end of a sentence. Delete the clause; the
  sentence is usually complete without it.
- **False agency** — "the data tells us," "the decision emerged," "the design wanted to be…"
  Decisions don't emerge; someone decides. Name the actor.
- **Synonym cycling** — rotating developers/engineers/practitioners/builders across a passage
  to avoid repeating a word. Repeat the word. Elegant variation reads as evasion.
- **Significance inflation** — "marks a watershed moment," "a testament to," "leaves an
  indelible mark." Replace with what actually happened, with a date.
- **Vague attribution** — "Experts believe," "Studies show," "Industry reports suggest." Name
  the source or cut the claim. In marketing copy this is also a legal exposure, not just a
  style problem.
- **Hedge stacking** — "could potentially," "may eventually unlock."
- **Confidence tics** — "It's worth noting," "Interestingly," "Surprisingly." If it were
  interesting, the reader would find it so unprompted.
- **False concession** — "While X has limitations, it remains remarkable."
- **Formulaic closers** — "Despite challenges, X continues to thrive." "Only time will tell."
  "The future looks bright." Cut the last paragraph; the piece almost always ends better one
  paragraph earlier.

## Register tells

Mostly a chat-assistant problem, but they leak into drafted copy:

- Sycophantic openers — "Great question!", "You're absolutely right!"
- Chatbot bookends — "Certainly! …Let me know if you'd like…"
- Acknowledgment loops — restating the request before answering it
- "Let's" constructions — "Let's dive in," "Let's break this down"
- Engagement hooks — "The catch?", "Here's the thing."
- Narrated candor — "I want to be upfront," "Two caveats I'd flag"
- Emotional flatline — claimed feeling with no texture: "What surprised me most…"
- Reasoning-chain leakage — "Let me think step by step" surviving into the final draft

## Artifacts — check before every publish

These are near-proof rather than signal, and they ship to production more often than they
should:

- **Citation debris:** `citeturn0search0`, `oaicite`, `contentReference`, `[cite: 1]`,
  `[span_1]`, `grok_render_citation_card_json`, `ppl-ai-file-upload`
- **`utm_source=chatgpt.com`** left in URLs
- **Unfilled placeholders:** `[Your Name]`, `[INSERT SOURCE]`, `2025-XX-XX`
- **Knowledge-cutoff disclaimers:** "As of my last update…"
- **Curly quotes and apostrophes** where straight ones belong — breaks code samples, CSV, and
  Markdown
- **Invisible Unicode** — non-breaking spaces, zero-width spaces and joiners. They break
  string matching, URLs, and word counts, and they survive copy-paste invisibly.
- **Fabricated citations** — invalid DOIs, dead links, references to sources that don't exist

## Don't overcorrect

Two failure modes on the other side:

**Manufactured roughness.** Deliberately misspelling, adding filler, or inserting fake
casualness to defeat a detector produces worse copy than the polished version. The goal is
prose with real rhythm, not prose with artificial noise.

**Purging useful constructions.** Em dashes are legitimate punctuation. Triads are a real
rhetorical device. Bold is useful for skimmers — see the layout guidance in
[`structure.md`](structure.md). The problem is never the device; it's the *uniform,
unconsidered* application of it. Ask "did I choose this?" rather than "is this on a list?"

**And don't claim a piece is human-written.** If asked whether copy was AI-drafted, say so.

## Sources

Compiled August 2026 from [Wikipedia: Signs of AI
writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (community-maintained,
the most example-dense catalogue), the [PAN 2026 detection
overview](https://arxiv.org/pdf/2602.09147), and the
[avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) pattern directory.

Caveat on provenance: much of the popular writing on this topic comes from AI-detector
vendors, who have a commercial interest in the problem appearing tractable. Specific figures
circulating in that material ("3–5× more em dashes") should be treated as marketing-adjacent.
The patterns above are reported consistently enough across independent sources to be worth
acting on; the effect sizes are not.
