# Zama Illustrations Skill

Generate whimsical, hand-drawn, brand-consistent 16:9 illustrations that explain Zama / FHE
concepts — featuring **Zami**, a small yellow creature that earnestly operates confidential
machinery without ever peeking inside.

Inspired by [Ian's Xiaohei illustrations skill](https://github.com/enitrat/ian-xiaohei-illustrations-english)
(see `NOTICE.md`), rebuilt with original Zama IP and brand rules.

There is a flat-vector sibling of this skill in `zama-illustrations-sharp/` (same workflow
and concepts, sharp-cornered vector Zami) — use that one for decks and product pages, this
one for a sketchbook/editorial feel.

## The two rules that make it Zama

1. **Yellow (#FFD209) = confidential.** Encrypted values are sealed, opaque yellow boxes.
2. **Sealed boxes never open.** Machines compute on them closed — that's FHE, drawn.

## Contents

```
SKILL.md                        # the skill: 5-step workflow
references/
  style-dna.md                  # visual language + Zama palette rules
  mascot-ip.md                  # Zami: appearance, personality, hard rules
  zama-concepts.md              # canonical metaphors for FHE/protocol concepts
  composition-patterns.md       # 8 structure types + originality method
  prompt-template.md            # fill-in template for the image model
  qa-checklist.md               # pass/fail criteria + fix strategies
NOTICE.md                       # attribution (MIT) and IP notes
```

## Install (Codex CLI)

```bash
git clone https://github.com/TatianaHbel/z-character.git
cp -r z-character/zama-illustrations ~/.codex/skills/
```

Then start a **new** Codex session (the skill list loads at startup) and confirm it's
registered by asking `what skills do you have available?`.

## Usage

1. Give the agent an article/doc and invoke the skill, e.g.:
   ```text
   Use the zama-illustrations skill. Illustrate this idea: information goes in,
   it gets encrypted, something happens to it while encrypted, and then it comes out.
   ```
   Don't describe the character, style, or colors — that's the skill's job.
2. For full articles, review the proposed shot list (4–8 images) before generating.
3. Images land in `assets/<article-slug>-illustrations/`.
4. Check results against `references/qa-checklist.md`; report recurring failures back
   so they get fixed in the skill, not by hand.

Requires an image-generation backend (e.g. gpt-image-1 via API, or an image-capable agent
runtime). The skill itself is model-agnostic: it produces the prompts and runs the QA loop.

## Status

v1 — canonical mascot locked for testing (final IP name/design pending team review).
`examples/prompts.md` lists the showcase shots; generate them and drop the results in
`examples/images/`. First-test iteration record lives in `examples/iterations/`.
Internal use only.
