# Headlines

Ogilvy found roughly five times as many people read the headline as read the body — which is
why he described the headline as consuming eighty cents of the advertising dollar. Caples
documented differences of up to 20x in response from headline variation alone, holding
everything else constant.

The practical consequence: obsess over the headline before anything else. A mediocre headline
kills brilliant body copy, because the body copy doesn't get read.

## Caples' principles

1. **Self-interest is paramount.** What's in it for *them*?
2. **News works.** "New," "Introducing," "At last."
3. **Curiosity alone is weak.** Combine it with self-interest.
4. **Positive outperforms negative.**
5. **Be specific.** "37 years" beats "many years."
6. **Use "you" and "your."** Direct address wins.

## The 4 U's scoring system (Masterson)

Rate each dimension 1–4:

| Dimension | Question |
|---|---|
| **Useful** | Is there a clear benefit to the reader? |
| **Urgent** | Is there a reason to act now? |
| **Unique** | Is it different from everything else they've seen? |
| **Ultra-specific** | Are there concrete details? |

**Score 12+ → strong. Below 10 → rewrite,** don't tweak.

Note that "urgent" is often the weakest dimension for software and B2B, where manufactured
urgency reads as dishonest. A 3/4/4/4 that scores 15 without faking urgency beats a 4/4/4/4
built on a fake deadline.

## Formulas that convert

| Type | Template |
|---|---|
| **How-to** | "How to [outcome] without [pain point]" |
| **Number list** | "[N] ways to [outcome] in [timeframe]" |
| **Question** | "Do you make these [N] mistakes in [area]?" |
| **Reason why** | "Why [common belief] is costing you [negative outcome]" |
| **Secret** | "The little-known [strategy] that [impressive result]" |
| **Warning** | "Warning: [common practice] may be [consequence]" |
| **Story** | "How I [achieved result] after [obstacle]" |

Caples' most famous, and worth studying because it stacks three mechanisms at once — story,
curiosity, and implied transformation:

> **"They laughed when I sat down at the piano — but when I started to play!"**

## Subheads

Subheads do five jobs: break up text, tell the story on their own, capture skimmers, create
entry points, and maintain momentum.

- Write them as **benefit statements with a curiosity element**
- Keep them to 8–12 words
- **Test:** someone reading only your subheads should understand the offer. If they can't, the
  subheads are decoration rather than structure.

## CTA buttons

- **Action verbs:** Get, Start, Claim, Join
- **First person can lift conversions:** "Get My Free Guide"
- **Outcome-specific, not mechanical:** "Start Saving Today," not "Submit"
- Contrasting color; repeat on long pages
- Amplify the value, not the action: `Create your website` beats `Sign up now`

## Working method

Write 20 headlines before judging any of them. The first five are the obvious ones — the
register everyone else in the category is already writing in. Score the batch with the 4 U's,
take the top two, and test them against each other rather than trying to pick a winner by
intuition. Hopkins' rule stands: opinions are worthless where data is available.

### Generate a distribution, not a list

Listing N variants mode-collapses: they come out near-duplicates of each other, all in the same
register. RLHF typicality bias pulls the model's instincts toward the most expected phrasing,
and the published training-free fix is to ask for a distribution instead of samples
(Verbalized Sampling, arXiv:2510.01171).

So: generate **8–10 candidates, each tagged with your estimated probability that a typical
copywriter handed this brief would produce it.** Then deliberately keep several
low-probability candidates in the shortlist.

| Headline | P(typical copywriter writes this) |
|---|---|
| "Ship faster with AI-powered code review" | 0.40 |
| "Catch the bug before your customer does" | 0.12 |
| "Your reviewer is asleep. The PR isn't." | 0.03 |

The low-probability tail is where the untested register lives. Keep it in the shortlist rather
than filtering to the ones that read most confidently — neither LLMs nor humans reliably
pre-judge winners, so variants exist to be tested, not ranked by taste. The 4 U's score decides
what's *shippable*, never which of two shippable headlines wins.
