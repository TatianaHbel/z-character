---
name: zama-illustrations-sharp
description: Generate Zama-style flat-vector in-article illustrations featuring Zami Sharp, the yellow sharp-cornered square mascot. Use when the user asks to illustrate Zama, FHE, encryption, confidential tokens, blockchain, or protocol concepts in a "sharp", "vector", "clean", "flat", or "geometric" style, or asks for "illustration", "shot list", "article illustration", or "remove title / revise image" tasks for decks, product pages, docs, or blog posts. Defaults to the Zami Sharp IP, pure white background, flat vector shapes, Zama yellow #FFD209 for anything confidential, sealed shapes that never open, and clean sans-serif annotations.
---

# Zama Absurdist In-Article Illustrations — Sharp (Vector Variant)

## Core Positioning

This skill generates 16:9 landscape illustrations for Zama articles, docs, and internal decks — turning key judgments, processes, structures, and metaphors from FHE and confidential-finance content into clean, absurdist, **flat-vector** visuals in Zama's brand palette.

This is the vector sibling of the hand-drawn `zama-illustrations` skill: same workflow, same concepts dictionary, same semantic rules — different visual execution. Use this variant when the output needs a more polished, brand-system look (decks, product pages); use the hand-drawn variant for a sketchbook, editorial feel (blog, docs).

The recurring visual identity is **Zami Sharp**: a creature whose body is one large solid Zama-yellow square with sharp 90-degree corners — the Zama logomark tile that grew legs — black dot eyes, thin straight black limbs, and a blank, earnest expression. Zami must actively perform the core conceptual action in every image, never decorate it.

The signature semantic rule: **yellow = confidential**. Anything encrypted or shielded is drawn as a sealed, opaque yellow shape. Sealed shapes are never shown open. Machines operate on them closed — that visual gag *is* FHE.

## Read These References First

Consult as needed:
- `references/style-dna.md` — flat-vector visual language, Zama palette, restrictions
- `references/mascot-ip.md` — Zami Sharp's appearance, personality, actions, and limitations
- `references/zama-concepts.md` — canonical visual metaphors for FHE / Zama Protocol concepts (shared with the hand-drawn variant)
- `references/composition-patterns.md` — structural approaches and original metaphor techniques
- `references/prompt-template.md` — single-image generation framework
- `references/approved-examples.md` — approved outputs with prompts; consult when the request resembles an existing example
- `references/qa-checklist.md` — validation criteria and revision guidelines

## Workflow Overview

**1. Digest the Article**
Extract the core argument, identify cognitive turning points, and determine which content benefits from visual explanation. Prioritize "cognitive anchor points": core judgments, state changes, before/after comparisons, forks in logic, or common pitfalls. For Zama content, check `references/zama-concepts.md` first — if a concept already has a canonical metaphor, reuse it for consistency across the team's illustrations.

**2. Propose Strategy First**
Offer a shot list noting which paragraph each image supports, its subject, core meaning, structure type, Zami's role, suggested elements, and annotation text. Recommend 4–8 images for standard articles; 1–3 for short pieces.

**3. Generate Single Images**
When explicitly requested, generate images individually without waiting for approval. Each image conveys one core structure through crisp flat-vector shapes, pure white background, minimal clean-lettered annotations (black primary, yellow highlights, red only for warnings), and generous whitespace. Use the template in `references/prompt-template.md`.

When a request resembles an approved example, read `references/approved-examples.md` and reuse its semantic choices, constraints, and composition lessons. Do not copy the example exactly unless the user asks for that specific composition.

Always pass `assets/mascot/zami-sharp-v1-reference.png` as an image reference to the image model on every generation — character consistency depends on it, not just on the text description. The user should never need to describe the character, the style, or the palette: all of that comes from this skill's references. The user only provides the content to illustrate.

**4. Check and Iterate**
Validate against `references/qa-checklist.md`. Regenerate if: Zami is merely decorative, a sealed shape is shown open, corners come back rounded, hand-drawn wobble creeps in, yellow drifts off #FFD209, the composition feels crowded, or the style veers toward infographics or cuteness.

**5. Save and Deliver**
Store final images in `assets/<article-slug>-illustrations/`, named sequentially: `01-topic-name.png`, `02-topic-name.png`. Report generation count, purpose of each image, save path, and relative strength of each illustration.

## Scope

For internal Zama use (product, docs, decks, blog drafts). Not a replacement for the design team's official brand illustrations — it's a fast visual-explanation tool for concepts.
