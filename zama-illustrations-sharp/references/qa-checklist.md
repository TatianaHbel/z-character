# QA Checklist — Sharp (Vector Variant)

Run every generated image through this list. Regenerate on any failure.

## Structure
- [ ] Landscape 16:9.
- [ ] One image conveys only one core structure/idea.
- [ ] The structural logic is readable within a few seconds, after an initial "huh, odd" reaction.
- [ ] Feels like a witty page from a design system — not a tutorial page, slide, or flowchart.

## Zami
- [ ] Zami is present and performing the core action (remove-Zami test: if the metaphor survives without it, reposition).
- [ ] Deadpan and earnest, not cute, cartoonish, or emoji-like.
- [ ] Matches the canonical reference: sharp 90-degree corners (zero radius), flat uniform yellow fill, equal dot eyes, straight line limbs.
- [ ] Every other character is an outline-only sharp Zami (same silhouette, empty white fill) — no invented blobs, humans, robots, or animals.
- [ ] Only the Zama operator is yellow-filled.

## Zama correctness
- [ ] Every sealed yellow shape is CLOSED. No open lids, transparency, x-ray views, or visible contents.
- [ ] Yellow is used only for: Zami, sealed/encrypted objects, and 1–2 flat emphasis marks. Nothing else is yellow.
- [ ] Yellow reads as bright Zama yellow (#FFD209), flat and uniform — not mustard, gold, pastel, or gradient.
- [ ] The metaphor is cryptographically honest (no bridges for same-chain shielding, no partial peeking, computation happens on closed shapes).
- [ ] Canonical concepts match `zama-concepts.md` (a registry looks like the card catalog, an auction like the sealed-box slot, etc.).

## Style
- [ ] Pure white background (#FFFFFF) — no texture, gradient, shadow, or tint.
- [ ] Crisp flat-vector rendering: smooth edges, constant stroke weight, no hand-drawn wobble, no sketch texture, no grain.
- [ ] Flat 2D: no 3D, perspective depth, bevels, glows, or sticker gloss.
- [ ] Corners sharp wherever the design allows — especially Zami's body (hard fail if rounded).
- [ ] ≥35% whitespace; main subject 40–60% of frame; one calm empty zone.
- [ ] ≤5–8 short labels, 1–4 words each, clean small sans lettering (not handwritten).
- [ ] Red appears only as a warning/problem marker, at most once. No orange, no blue.
- [ ] No title in a corner; no structure-type label; no ZAMA wordmark/logomark inside the image.

## Refinement strategies

When an image fails:
- Too crowded → cut elements until one machine and one action remain.
- Too cute / emoji-like → equalize the dot eyes, remove mouth/gloss/blush, straighten the pose, flatten everything.
- Too diagram-y → replace boxes-and-arrows with one physical low-tech machine drawn geometrically.
- Too similar to a previous image → change the metaphor, not just the layout.
- Rounded corners or sketchy wobble → use the "fix rounded corners / sketchy drift" edit prompt.
- Wrong yellow / gradient yellow → use the "fix off-brand yellow" edit prompt.
- Shape drawn open → regenerate; this is a hard fail, never patch around it.
