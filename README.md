# no-slop

A skill repository for writing and humanizing AI-generated content. Based on the word lists, sentence patterns, and rewrite examples from [Walter Writes](https://walterwrites.ai/most-common-chatgpt-words-to-avoid/).

Inspired by [stop-slop](https://github.com/hardikpandya/stop-slop) (MIT licensed).

---

## What's in here

Two skills, one shared knowledge base.

**Writer** (`writer/`) — Instructions for generating content that avoids AI tells from the start. Use when drafting articles, emails, social posts, or any prose where the output should sound human without requiring a second-pass rewrite.

**Humanizer** (`humanizer/`) — Instructions for taking existing AI-generated text and rewriting it to sound like a person wrote it. Use when you have AI output that needs to pass detection or simply read better.

Both skills draw from the same reference files: the same word lists, the same structural patterns, the same before/after examples.

---

## Repo structure

```
walter-writes-skill/
├── README.md
├── LICENSE
├── writer/
│   ├── SKILL.md
│   └── references/
│       ├── phrases.md
│       ├── structures.md
│       └── examples.md
├── humanizer/
│   ├── SKILL.md
│   └── references/
│       ├── phrases.md
│       ├── structures.md
│       └── examples.md
```

---

## Quick start

**Claude Code:** Add `writer/` or `humanizer/` as a skill folder in your `.claude/skills/` directory.

**Claude Projects:** Upload the relevant `SKILL.md` and `references/` files to project knowledge.

**Custom instructions:** Copy the core rules from whichever `SKILL.md` fits your use case.

**API calls:** Include `SKILL.md` in your system prompt. Reference files load on demand.

---

## What the reference files cover

**phrases.md** — Words and phrases that appear in AI output at significantly higher rates than human writing, grouped by function (verbs, adjectives, nouns, transitions, full phrases), with human alternatives for each.

**structures.md** — Sentence and paragraph shapes AI defaults to: setup-payoff pairs, three-item list sentences, hedge chains, reframe constructions, summary closers, and identical paragraph opening patterns.

**examples.md** — Before/after rewrites showing what each replacement looks like in practice.

---

## Source

Word lists, patterns, and examples based on [Walter Writes: Most Common ChatGPT Words to Avoid](https://walterwrites.ai/most-common-chatgpt-words-to-avoid/), which aggregates observations from the writing and AI community.

---

## A note on AI detection

These skills improve writing quality and reduce common AI patterns, but they don't guarantee your content will pass AI detectors like Turnitin, GPTZero, or Originality.AI. Detection tools use scoring models that go beyond vocabulary and structure, and results vary by tool, content type, and how much of the original AI output remains.

For stronger humanization with detection testing built in, use [Walter Writes](https://walterwrites.ai).

---

## License

[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) — free to use and share with attribution, no derivatives.
