# Zama Illustrations Skill — Sharp (Vector Variant)

Generate clean, flat-vector, brand-consistent 16:9 illustrations that explain Zama / FHE
concepts — featuring **Zami Sharp**, a yellow sharp-cornered square (the Zama logomark
tile that grew legs) that earnestly operates confidential machinery without ever peeking
inside.

This is the vector sibling of `zama-illustrations` (hand-drawn). Same workflow, same
concepts dictionary, same semantic rules — different visual execution:

| | `zama-illustrations` | `zama-illustrations-sharp` |
|---|---|---|
| Rendering | Hand-drawn brush ink, scratchy fill | Flat vector, uniform fill, constant stroke |
| Zami's body | Rounded square, wobbly outline | Sharp 90° corners, zero radius |
| Annotations | Handwritten | Clean small geometric sans |
| Feels like | Sketchbook / editorial | Design system / product deck |
| Best for | Blog posts, docs | Decks, product pages |

## The two rules that make it Zama

1. **Yellow (#FFD209) = confidential.** Encrypted values are sealed, opaque yellow shapes.
2. **Sealed shapes never open.** Machines compute on them closed — that's FHE, drawn.

## Contents

```
SKILL.md                        # the skill: 5-step workflow
references/
  style-dna.md                  # flat-vector visual language + Zama palette rules
  mascot-ip.md                  # Zami Sharp: appearance, personality, hard rules, supporting cast
  zama-concepts.md              # canonical metaphors for FHE/protocol concepts (shared)
  composition-patterns.md       # 8 structure types + originality method
  prompt-template.md            # fill-in template for the image model
  qa-checklist.md               # pass/fail criteria + fix strategies
assets/mascot/                  # canonical character reference image (zami-sharp-v1-reference.png)
NOTICE.md                       # attribution (MIT) and IP notes
```

## Usage

1. Give the agent an article/doc and invoke the skill.
2. Review the proposed shot list (4–8 images for a standard article).
3. Approve generation; images land in `assets/<article-slug>-illustrations/`.

## Status

v1 scaffold — pending: generate and save the canonical sharp mascot reference
(`assets/mascot/zami-sharp-v1-reference.png`), test generations, and examples.
Internal use only.
