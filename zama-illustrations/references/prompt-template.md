# Image Generation Prompt Template

Generate each image separately. Replace the variables based on the article content — do not combine multiple images into one.

Always attach `assets/mascot/zami-v1-reference.png` as an image reference alongside this prompt: the text describes the character, but the reference image is what keeps it identical across generations.

```text
Generate one standalone 16:9 horizontal article illustration.

Visual DNA:
PURE WHITE background (#FFFFFF exactly — not gray, not off-white, not tinted). Minimalist hand-drawn black line art with real ink energy: wobbly, slightly ragged pen and brush lines with visible stroke texture, never vector-smooth, never clean digital lines. Lots of empty white space. Sparse handwritten English annotations in black, with occasional yellow highlight-marker emphasis and at most one red warning element. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required (match the reference exactly):
Zami: a creature whose body is one large solid rounded-square in bright yellow (#FFD209) — the body IS the face, about 80% of its height. The yellow fill is scratchy dry-paint/crayon texture with lighter streaks and small white gaps near the edges. The outline is a chunky, wobbly black brush line, clearly hand-inked. Two small black dot eyes set wide apart on the upper third, slightly uneven in size. No mouth. Two very thin black stick arms hanging from near the top corners, two thin black stick legs with tiny foot hooks. Blank, patient, deadpan expression. Zami must perform the core conceptual action, not decorate the scene. Serious, earnest, slightly bizarre — not cute.

Any other characters in the scene (observers, outsiders, "the public") must be the SAME rounded-square silhouette drawn with black outline only and empty white fill — no yellow, same dot eyes, same stick limbs. Never invent different character designs: no blobs, humans, robots, or animals. Yellow fill is reserved for the one Zama operator.

Semantic color rule:
Bright yellow (#FFD209) means "confidential/encrypted". Encrypted values are sealed, opaque, solid-yellow boxes that are NEVER shown open, transparent, or with visible contents. Public/plaintext objects are black outline on white. Machines operate on sealed boxes while they stay closed.

Theme:
{the theme of the illustration}

Structure type:
{Workflow / Partial system / Before-after comparison / Character state / Conceptual metaphor / Layered method / Map route / Mini comic panels}

Core idea:
{the one core meaning this image should convey}

Composition:
{the concrete scene: where Zami is, what it's doing, what the main objects are, how information flows}

Suggested elements:
{element 1} / {element 2} / {element 3} / {element 4}

English handwritten labels:
{label 1} / {label 2} / {label 3} / {label 4} / {optional label 5}

Color use:
Black for line art, structure, and primary labels. Yellow #FFD209 only for Zami's body, sealed encrypted boxes, and one or two highlight strokes on the main flow. Red only if there is a genuine warning/problem to mark, at most one element. No orange, no blue, no other colors.

Constraints:
One image explains only one core structure. Main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. At most 5-8 short handwritten English labels. No title in the top-left corner. Do not write the structure type on the image. Not a formal diagram, course slide, or dense explainer. Do not copy prior examples; invent a fresh visual metaphor for this specific content. Clear but not instructional, interesting but not childish, strange but clean.
```

## Image Editing Prompts

Remove a stray title:

```text
Edit the provided image. Remove only the handwritten title "{text to remove}" and its underline from the top-left corner. Fill that area with the same clean white background. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Fix off-brand yellow:

```text
Edit the provided image. Shift all yellow elements to bright Zama yellow #FFD209, flat fill, no gradient. Change nothing else: line work, composition, labels, background, aspect ratio.
```

Enhance the sense of absurdity:

```text
Regenerate this illustration with the same core meaning and simple layout, but make Zami more central to the conceptual action. Zami should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute. All sealed yellow boxes stay closed.
```
