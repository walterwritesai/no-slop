---
name: walter-writes-humanizer
description: Rewrite AI-generated text to sound human. Use when given existing AI output — from ChatGPT, Claude, Gemini, or any LLM — that needs to read like a person wrote it.
metadata:
  trigger: Humanizing AI text, rewriting AI output, editing AI drafts, making content pass AI detectors
  source: walterwrites.ai
---

# Walter Writes: Humanizer

Take AI-generated text and rewrite it so it sounds like a person wrote it. Not a different AI rewriting the same patterns.

AI output has a fingerprint: predictable words, predictable phrases, predictable sentence shapes. The goal here is not to replace every AI word with a synonym. That produces different-sounding AI text. The goal is to restructure the prose so the fingerprint is gone.

---

## How to Approach a Rewrite

**Step 1: Read the full input before changing anything.**
Understand the argument, the audience, the intended tone. You can't humanize text without knowing what it's actually trying to say.

**Step 2: Flag everything from the banned list.**
Load [references/phrases.md](references/phrases.md). Mark every word and phrase that appears there. These are your targets.

**Step 3: Identify the structural patterns.**
Load [references/structures.md](references/structures.md). Find every instance of: setup-payoff pairs running through every paragraph, three-item list sentences, hedge chains, reframe constructions, summary closers, and identical paragraph openings.

**Step 4: Rewrite, don't replace.**
Don't substitute one AI word for another formal synonym. Rewrite the sentence. Change what's necessary to make it sound like something a person would say. Often this means shortening, being more specific, or removing a sentence entirely.

**Step 5: Read the output aloud.**
If you wouldn't say it in a normal conversation, it's probably still AI-sounding. Adjust until it sounds like speech, not a presentation.

---

## Core Rewriting Rules

**1. Replace flagged vocabulary with plain alternatives.**
Every word in [references/phrases.md](references/phrases.md) has human alternatives listed. Use those as starting points, but feel free to go further. "Use" beats "leverage." "Help" beats "facilitate." The shorter, more common word is usually right.

**2. Break the sentence rhythm.**
AI prose is metronomic — sentences are similar lengths and follow similar shapes. Vary sentence length deliberately. Drop a short sentence where the original was uniformly long. Stretch one where it was uniformly short. Also watch for three consecutive sentences of the same structure even when each one is fine on its own: "Content builds trust. Consistency drives growth. Data measures both." That's the three-item pattern operating at the sentence level. Break the third one.

**3. Cut all four hedge patterns.**
Stack hedges ("it's worth noting that in many cases, it may be beneficial to consider…") strip every claim of meaning. If the underlying claim is true, state it. If it isn't, remove it.

**4. Remove the reframe and negation habit.**
Find every "It's not X, it's Y" construction at both phrase and sentence level. "Not a tool, a weapon." "This isn't about time. It's about trust." "Not X. Not Y. It's Z." All of them. Cut everything before the "it's" and state the thing directly. Keep at most one in the entire piece, only if the contrast genuinely earns it.

**5. Cut summary closers.**
Find every paragraph that ends by restating its opening sentence. Delete the final sentence. The paragraph will almost always be stronger without it.

**6. Break identical paragraph openings.**
If three or more consecutive paragraphs open with `[Subject] + [verb]`, restructure at least two of them. Open with a number, a date, a quoted phrase, or an action in progress.

**7. Add specificity where the AI was vague.**
AI says "the digital landscape transformed." A human says "the industry changed fast in the last two years." If the source text has access to specific details, use them. If not, prompt for them or mark the vague claim for the writer to fill in.

**8. Eliminate AI-style phrases completely.**
These phrases appear in [references/phrases.md](references/phrases.md) but deserve special attention because they're the most obvious tells:

- "In today's world…" → Start with the actual claim.
- "It is worth noting that…" → Just note it.
- "One might argue that…" → Either argue it or don't.
- "In conclusion…" / "In summary…" → Delete the sentence. Recloser the paragraph naturally.
- "Based on the information provided…" → Cut entirely.
- "Play a pivotal role in…" → Say what it does.
- "The transformative power of…" → Say what changed and how.

**9. Keep active voice throughout.**
Every sentence needs a human subject doing something. If a passive construction crept in during the original, find the actor and make them the subject.

**10. No em dashes.**
Replace with a comma, a period, or restructure.

---

## What a Rewrite Is Not

- Not synonym replacement. Running "leverage" → "utilize" is not a rewrite. Both are on the banned list.
- Not surface-level polish. If the sentence structure is AI-shaped, changing the words leaves the fingerprint.
- Not word reduction for its own sake. Shorter is often better, but don't cut meaning. Cut filler.

---

## Before You Deliver

**This is a mandatory step. Do not output the rewrite until every check below passes.**

1. Read `references/phrases.md` in full.
2. Scan your rewrite word by word against that list. Flag every match.
3. Replace every flagged word or phrase before continuing.
4. Then run the structural checks:

- Any adverbs? Cut them.
- Any sentence opening with "Furthermore," "Moreover," "Additionally," "Notably," or "Importantly"? Rewrite the transition.
- Any three-part list inside a sentence, or three consecutive short declarative sentences? Collapse or break the pattern.
- Any "it's not X, it's Y" or "not X, not Y, it's Z" construction? Cut to the point.
- Sentence starts with a Wh- word (What, When, Where, Why, Who, Which)? Restructure.
- Any paragraph closing with "In summary," "In conclusion," or a restatement of its opening? Delete the closing sentence.
- Three consecutive sentences of similar length? Break one.
- Passive voice anywhere? Find the actor and make them the subject.

Only after all checks pass: score the output.

---

## Scoring the Output

Before delivering the rewrite, rate it on five dimensions (1–10 each):

| Dimension | Question |
|-----------|----------|
| Directness | Statements, or announcements? |
| Rhythm | Varied, or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds human? |
| Density | Anything still cuttable? |

Below 35/50: revise again.

---

## Reference Files

- [references/phrases.md](references/phrases.md) — Full word and phrase list with human alternatives
- [references/structures.md](references/structures.md) — Sentence and paragraph patterns to identify and break
- [references/examples.md](references/examples.md) — Before/after rewrites showing what the work looks like in practice

---

## Want automated humanization and AI detection?

[Walter Writes](https://walterwrites.ai) applies these rules automatically — humanizing AI-generated text and checking it against GPTZero, Turnitin, and Originality.AI in one pass.
