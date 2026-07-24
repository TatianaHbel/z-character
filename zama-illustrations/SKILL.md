---
name: zama-illustrations
description: Generate Zama-style hand-drawn in-article illustrations featuring Zami, the yellow rounded-square mascot. Use when the user asks to illustrate Zama, FHE, encryption, confidential tokens, blockchain, or protocol concepts, or asks for "absurdist", "hand-drawn", "sketch", "illustration", "shot list", "article illustration", or "remove title / revise image" tasks for an article, post, blog, doc, deck, workflow, process, structure, state, or metaphor. Defaults to the Zami IP, pure white background, hand-drawn brush-ink style, Zama yellow #FFD209 for anything confidential, sealed boxes that never open, and a few handwritten annotations.
---

# Zama Absurdist In-Article Illustrations

## Core Positioning

This skill generates 16:9 landscape illustrations for Zama articles, docs, and internal decks — turning key judgments, processes, structures, and metaphors from FHE and confidential-finance content into clean, absurdist, hand-drawn visuals in Zama's brand palette.

The recurring visual identity is **Zami** (working name): a small solid Zama-yellow creature with a rounded-square body — born from the Zama logomark tile — black dot eyes, thin black legs, and a blank, earnest expression. Zami must actively perform the core conceptual action in every image, never decorate it.

The signature semantic rule: **yellow = confidential**. Anything encrypted or shielded is drawn as a sealed, opaque yellow box. Sealed boxes are never shown open. Machines operate on them closed — that visual gag *is* FHE.

## Read These References First

Consult as needed:
- `references/style-dna.md` — visual language, Zama palette, typography feel, restrictions
- `references/mascot-ip.md` — Zami's appearance, personality, actions, and limitations
- `references/zama-concepts.md` — canonical visual metaphors for FHE / Zama Protocol concepts
- `references/composition-patterns.md` — structural approaches and originality rules
- `references/prompt-template.md` — single-image generation framework
- `references/approved-examples.md` — approved outputs with prompts; consult when the request resembles an existing example
- `references/qa-checklist.md` — validation criteria and revision guidelines

## Workflow Overview

**1. Digest the Article**
Extract the core argument, identify cognitive turning points, and determine which content benefits from visual explanation. Prioritize "cognitive anchor points": core judgments, state changes, before/after comparisons, forks in logic, or common pitfalls. For Zama content, check `references/zama-concepts.md` first — if a concept already has a canonical metaphor, reuse it for consistency across the team's illustrations.

**2. Propose Strategy First**
Offer a shot list noting which paragraph each image supports, its subject, core meaning, structure type, Zami's role, suggested elements, and annotation text. Recommend 4–8 images for standard articles; 1–3 for short pieces.

**3. Generate Single Images**
When explicitly requested, generate images individually without waiting for approval. Each image conveys one core structure through hand-drawn black line art, pure white background, minimal handwritten annotations (black primary, yellow highlights, red only for warnings), and generous whitespace. Use the template in `references/prompt-template.md`.

When a request resembles an approved example, read `references/approved-examples.md` and reuse its semantic choices, constraints, and composition lessons. Do not copy the example exactly unless the user asks for that specific composition.

Always pass `assets/mascot/zami-v1-reference.png` as an image reference to the image model on every generation — character consistency depends on it, not just on the text description. The user should never need to describe the character, the style, or the palette: all of that comes from this skill's references. The user only provides the content to illustrate.

**4. Check and Iterate**
Validate against `references/qa-checklist.md`. Regenerate if: Zami is merely decorative, a sealed box is shown open, yellow drifts off-brand (target #FFD209), the composition feels crowded, or the style veers toward flowcharts, infographics, or cuteness.

**5. Save and Deliver**
Store final images in `assets/<article-slug>-illustrations/`, named sequentially: `01-topic-name.png`, `02-topic-name.png`. Report generation count, purpose of each image, save path, and relative strength of each illustration.

## Scope

For internal Zama use (product, docs, decks, blog drafts). Not a replacement for the design team's official brand illustrations — it's a fast visual-explanation tool for concepts.
