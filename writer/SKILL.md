---
name: walter-writes-writer
description: Write content that avoids AI tells from the start. Use when generating any prose — articles, emails, social posts, reports — where the output should sound human, not machine-made.
metadata:
  trigger: Writing original content, drafting from scratch, generating prose in any format
  source: walterwrites.ai
---

# Walter Writes: Writer

Write prose that reads like a person wrote it. Not like a language model predicting the next word.

AI has a fingerprint. It shows up in specific words, phrases, and sentence patterns that appear so consistently across generated output that readers sense something is off, even when they can't say why. This skill keeps that fingerprint out of your work from the first sentence.

---

## Core Rules

**1. Avoid the banned vocabulary.**
Before writing, load the word list in [references/phrases.md](references/phrases.md). These words are not wrong — they're overused. When they appear in your output, replace them with the alternatives listed alongside each one.

**2. Don't open with AI phrases.**
Never start with "In today's world," "It is worth noting that," "One might argue that," or "In conclusion." Get to the point immediately.

**3. Use plain verbs.**
"Use" beats "leverage." "Help" beats "facilitate." "Start" beats "embark." Choose the shorter, more common word unless the specific one earns its place.

**4. Vary sentence length.**
Mix short and long sentences throughout. Two consecutive sentences of the same length will register as metronomic. Short sentences land hard. Longer ones carry nuance, build context, and give readers room to follow a thought before you close it.

**5. Cut transitions that add no meaning.**
"Furthermore," "Moreover," and "Consequently" are grammar-book connectors. Use "also," "but," "so," or nothing. Let the logic carry the paragraph without announcement.

**6. Be specific.**
"The tech industry changed fast" beats "the digital landscape underwent a significant transformation." Name the thing, the time, the number. Abstract nouns (landscape, realm, tapestry, synergy) are filler.

**7. Two items, not three — at every level.**
AI defaults to threes inside sentences ("fast, reliable, and affordable") and across sentences ("Content builds trust. Consistency drives growth. Data measures both."). Both flatten the rhythm the same way. Two items create contrast. Three become a pattern. Break it after two.

**8. No negation before the point.**
"It's not X, it's Y" — cut everything before the "it's." "Not X, not Y, it's Z" — same rule, worse offense. This applies at the phrase level ("not a tool, a weapon") and the sentence level ("This isn't about time. It's about trust."). Readers don't need to be told what something isn't. State what it is.

**9. No hedge chains.**
One hedge is fine. "It's worth noting that in many cases, it may be beneficial to consider…" is four hedges stacked. If you believe something, say it. If you don't, cut it.

**10. Active voice.**
Every sentence needs a human subject doing something. "The team used new ideas" beats "innovative solutions were leveraged." No inanimate objects performing human actions.

**11. No em dashes.**
Remove them. Use a comma, a period, or restructure the sentence.

---

## Before You Deliver

**This is a mandatory step. Do not output the text until every check below passes.**

1. Read `references/phrases.md` in full.
2. Scan your draft word by word against that list. Flag every match.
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

Only after all checks pass: output the text.

---

## Structural Patterns to Avoid

AI defaults to a small set of sentence and paragraph shapes. See [references/structures.md](references/structures.md) for the full breakdown with examples. The four sentence patterns to watch for:

- **Setup-payoff pair** — short declaration followed by long explanation, repeated every paragraph
- **Three-item pattern** — "fast, reliable, and affordable" inside a sentence, or three consecutive short declarative sentences in a row; both flatten the rhythm the same way
- **Hedge chain** — stacked qualifiers that soften every claim into nothing
- **Reframe construction** — "it's not X, it's Y" at phrase or sentence level; "not X, not Y, it's Z" is the worst version; cut everything before the "it's" and state the thing directly

And two paragraph patterns:

- **Summary closer** — restating the paragraph's point in the final sentence
- **Identical opening pattern** — every paragraph starting with `[Subject] + [verb]`

---

## Tone Calibration

Human writing has texture. It has rhythm. It makes choices that don't follow the path of least resistance.

A few signals of writing that sounds human:

- Sentences of different lengths in the same paragraph
- At least one specific detail (a number, a name, a date, an example) per section
- Transitions that don't announce themselves
- Endings that don't restate what came before
- Occasional friction — a counterpoint, a caveat, an admission

A few signals that it still sounds like AI:

- Every paragraph structured identically
- No sentence shorter than 12 words
- Every claim has a three-item justification
- All transitions are textbook connectors
- Nothing specific appears anywhere

---

## Reference Files

- [references/phrases.md](references/phrases.md) — Full word and phrase list with human alternatives
- [references/structures.md](references/structures.md) — Sentence and paragraph patterns to break
- [references/examples.md](references/examples.md) — Before/after rewrites
