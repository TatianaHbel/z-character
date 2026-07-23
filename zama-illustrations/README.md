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

## Usage

1. Give the agent an article/doc and invoke the skill.
2. Review the proposed shot list (4–8 images for a standard article).
3. Approve generation; images land in `assets/<article-slug>-illustrations/`.

Requires an image-generation backend (e.g. gpt-image-1 via API, or an image-capable agent
runtime). The skill itself is model-agnostic: it produces the prompts and runs the QA loop.

## Status

v1 scaffold — pending: mascot design validation (generate candidates, pick final look + name),
example illustrations from a real Zama article, and a `scripts/generate` helper for the chosen
image backend. Internal use only.
