# Image Generation Prompt Template — Sharp (Vector Variant)

Generate each image separately. Replace the variables based on the article content — do not combine multiple images into one.

Always attach `assets/mascot/zami-sharp-v1-reference.png` as an image reference alongside this prompt: the text describes the character, but the reference image is what keeps it identical across generations.

```text
Generate one standalone 16:9 horizontal article illustration.

Visual DNA:
PURE WHITE background (#FFFFFF exactly — not gray, not off-white, not tinted). Clean FLAT
VECTOR illustration: crisp geometric shapes, perfectly smooth edges, uniform solid fills,
constant stroke weight, sharp corners wherever possible. Flat 2D only — no 3D, no
perspective depth, no bevels, no gloss. Lots of empty white space. Sparse short English
annotations in clean small geometric sans lettering, black, with occasional flat yellow
emphasis bars and at most one red warning element. Absurd ideas executed with brand-system
discipline. No gradients, no shadows, no textures, no hand-drawn wobble, no sketch lines,
no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required (match the reference exactly):
Zami Sharp: a creature whose body is one large solid SQUARE with sharp, perfect 90-degree
corners (zero corner radius) in bright yellow (#FFD209), completely flat uniform fill —
the body IS the face, about 80% of its height. Two small black circular dot eyes set wide
apart on the upper third, equal size. No mouth. Two very thin straight black line arms
from near the top corners and two thin straight black line legs with small right-angle
feet, all constant line weight. Blank, patient, deadpan expression. Zami must perform the
core conceptual action, not decorate the scene. Serious, earnest, slightly bizarre — not
cute, not an emoji.

Any other characters in the scene (observers, outsiders, "the public") must be the SAME
sharp-square silhouette drawn with black outline only and empty white fill — no yellow,
same dot eyes, same straight line limbs. Never invent different character designs: no
blobs, humans, robots, or animals. Yellow fill is reserved for the one Zama operator.

Semantic color rule:
Bright yellow (#FFD209) means "confidential/encrypted". Encrypted values are sealed,
opaque, solid-yellow shapes that are NEVER shown open, transparent, or with visible
contents. Public/plaintext objects are black stroke on white. Machines operate on sealed
shapes while they stay closed.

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

English labels (clean small sans lettering):
{label 1} / {label 2} / {label 3} / {label 4} / {optional label 5}

Color use:
Black for strokes, structure, and primary labels. Yellow #FFD209 only for Zami's body,
sealed encrypted shapes, and one or two flat emphasis marks on the main flow. Red only if
there is a genuine warning/problem to mark, at most one element. No orange, no blue, no
other colors, no gradients.

Constraints:
One image explains only one core structure. Main subject around 40%-60% of the canvas.
Preserve at least 35% blank white space. At most 5-8 short labels. No title in the
top-left corner. Do not write the structure type on the image. Not a formal diagram,
course slide, or dense explainer. Do not copy prior examples; invent a fresh visual
metaphor for this specific content. Clear but not instructional, interesting but not
childish, strange but precise.
```

## Image Editing Prompts

Remove a stray title:

```text
Edit the provided image. Remove only the title "{text to remove}" from the corner. Fill
that area with the same clean white background. Preserve everything else exactly:
characters, labels, shapes, stroke style, composition, aspect ratio, and image quality.
Do not add any new text or objects.
```

Fix off-brand yellow:

```text
Edit the provided image. Shift all yellow elements to bright Zama yellow #FFD209, flat
uniform fill, no gradient. Change nothing else: strokes, composition, labels, background,
aspect ratio.
```

Fix rounded corners / sketchy drift:

```text
Edit the provided image. Make all square shapes truly sharp-cornered (zero corner radius)
and all strokes perfectly clean and constant-width — remove any hand-drawn wobble, texture,
or sketchiness. Change nothing else: composition, labels, colors, aspect ratio.
```

Enhance the sense of absurdity:

```text
Regenerate this illustration with the same core meaning and simple layout, but make Zami
more central to the conceptual action. Zami should be doing the strange work that explains
the idea, not standing beside the diagram. Keep it flat, geometric, sparse, and not cute.
All sealed yellow shapes stay closed.
```
