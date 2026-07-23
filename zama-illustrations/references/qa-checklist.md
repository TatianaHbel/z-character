# QA Checklist

Run every generated image through this list. Regenerate on any failure.

## Structure
- [ ] Landscape 16:9.
- [ ] One image conveys only one core structure/idea.
- [ ] The structural logic is readable within a few seconds, after an initial "huh, odd" reaction.
- [ ] Feels like a bizarre product sketch on a blank sheet — not a tutorial page, slide, or flowchart.

## Zami
- [ ] Zami is present and performing the core action (remove-Zami test: if the metaphor survives without it, reposition).
- [ ] Deadpan and earnest, not cute or cartoonish.
- [ ] Matches the canonical reference: scratchy yellow fill, chunky wobbly brush outline, uneven dot eyes, stick limbs.
- [ ] Every other character is an outline-only Zami (same silhouette, empty white fill) — no invented blobs, humans, robots, or animals.
- [ ] Only the Zama operator is yellow-filled.

## Zama correctness
- [ ] Every sealed yellow box is CLOSED. No open lids, transparency, x-ray views, or visible contents.
- [ ] Yellow is used only for: Zami, sealed/encrypted objects, and 1–2 highlight strokes. Nothing else is yellow.
- [ ] Yellow reads as bright Zama yellow (#FFD209), not mustard, gold, or pastel.
- [ ] The metaphor is cryptographically honest (no bridges for same-chain shielding, no partial peeking, computation happens on closed boxes).
- [ ] Canonical concepts match `zama-concepts.md` (a registry looks like the card catalog, an auction like the sealed-box slot, etc.).

## Style
- [ ] Pure white background — no texture, gradient, shadow, or tint.
- [ ] Thin, slightly wobbly black line art; nothing polished-vector.
- [ ] ≥35% whitespace; main subject 40–60% of frame; one calm empty zone.
- [ ] ≤5–8 short handwritten labels, 1–4 words each.
- [ ] Red appears only as a warning/problem marker, at most once. No orange, no blue.
- [ ] No title in a corner; no structure-type label; no ZAMA wordmark/logomark inside the image.

## Refinement strategies

When an image fails:
- Too crowded → cut elements until one machine and one action remain.
- Too cute → flatten Zami's expression, remove smiles/blush/sparkles, straighten the pose.
- Too diagram-y → replace boxes-and-arrows with one physical low-tech machine.
- Too similar to a previous image → change the metaphor, not just the layout.
- Wrong yellow / gradient yellow → use the "fix off-brand yellow" edit prompt.
- Box drawn open → regenerate; this is a hard fail, never patch around it.
