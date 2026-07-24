# Approved Examples - Sharp

Use these examples when a future request resembles the same concept, structure, or visual problem. Reuse the semantic decisions and QA lessons; vary the layout when the user asks for a new image.

## ERC-20 vs ERC-7984 Vesting

Approved image:
`assets/reference-images/erc20-vs-erc7984-vesting-comparison.png`

Why it works:
- The two vesting flows are mirrored, so the mechanism reads as identical.
- The ERC-20 side exposes `420,000 TKN` as readable ledger text.
- The ERC-7984 side stores a sealed yellow encrypted value and a public handle.
- Public observers are outline-only Zamis with eye icons; question marks only appear on the confidential side.
- The beneficiary-only thought bubble communicates local decryption without opening the sealed value.

Prompt used:

```text
Generate one standalone 16:9 horizontal article illustration.

Visual DNA:
PURE WHITE background (#FFFFFF exactly). Clean FLAT VECTOR illustration: crisp geometric shapes, perfectly smooth edges, uniform solid fills, constant black stroke weight, sharp corners wherever possible. Flat 2D only: no 3D, no perspective depth, no bevels, no gloss. Lots of empty white space. Clean small geometric sans lettering only. Absurd ideas executed with brand-system discipline. No gradients, no shadows, no textures, no hand-drawn wobble, no sketch lines, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
Zami Sharp: one large solid SQUARE body with sharp perfect 90-degree corners in bright yellow #FFD209, flat uniform fill. The body is the face, with two small black circular dot eyes set wide apart on the upper third, no mouth. Thin straight black line arms and legs with right-angle feet. Blank, patient, deadpan expression. Zami must perform the core conceptual action.

Supporting public observers:
All observers must be outline-only sharp-square Zamis: black outline square bodies, white fill, same dot eyes and line limbs. No other character types.

Semantic color rule:
Yellow #FFD209 means confidential/encrypted only. Encrypted values are sealed opaque solid-yellow shapes, never open, never transparent, no visible contents. Public/plaintext values are black stroke on white with visible text. Machines operate on sealed values while they stay closed.

Theme:
Side-by-side comparison of traditional public ERC-20 vesting and confidential ERC-7984 vesting. The vesting mechanism is identical; only visibility changes.

Structure type:
Before-after comparison

Core idea:
Both sides show the same vesting smart contract releasing tokens over time to a beneficiary on a public chain. Left exposes the vested amount to everyone. Right stores a confidential encrypted handle publicly, while only the beneficiary can decrypt the real amount locally.

Composition:
Split the canvas into two mirrored halves with a thin vertical black gap line. Do not make a formal slide; make it feel like two matching low-tech machines on the same white page.

LEFT HALF:
Top small label centered above the left machine: "ERC-20 public".
Draw a black-outline blockchain rail along the bottom with small linked rectangles. On it sits a simple black-outline vesting smart contract machine: a rectangular box with a small clock icon and the label "vesting". A black line releases a simple public token note to an outline beneficiary Zami. The token note clearly shows the readable amount "420,000 TKN" in black. Around the left ledger, place three outline-only observer Zamis with small black eye icons pointing toward the readable amount. The observers can plainly see it.

RIGHT HALF:
Top small label centered above the right machine: "ERC-7984 confidential".
Draw the exact same blockchain rail, exact same vesting smart contract machine, exact same clock icon, same release line, and same outline beneficiary Zami position. Instead of a readable amount on the ledger, show a sealed solid-yellow square block on the chain with a small public handle label beside it: "0x7A...9F". Around the right ledger, place three outline-only observer Zamis with black eye icons looking at the sealed yellow block, plus small question marks near the eye icons. They can see that something exists but cannot read the balance. Above the right beneficiary only, draw a small thought bubble containing "420,000 TKN" to show local decryption. Keep the thought bubble black-outline white fill, not yellow.

Place one yellow Zami Sharp in the center gutter between the two halves, pulling a single horizontal synchronization lever connected to both vesting machines, showing that both vesting mechanisms behave identically. Zami is the only yellow character and is actively making the two flows release on the same schedule.

Suggested elements:
mirrored vesting machines / blockchain rails / public amount note / sealed encrypted handle / observer eye icons / beneficiary thought bubble / synchronization lever

English labels, clean small sans lettering only:
"ERC-20 public" / "ERC-7984 confidential" / "vesting" / "420,000 TKN" / "0x7A...9F" / "same schedule" / "publicly visible" / "local decrypt"

Color use:
Black for all strokes, labels, machines, eye icons, rails, observers, and public token text. Yellow #FFD209 only for Zami Sharp's body and the sealed confidential encrypted block on the right. No yellow on the left public amount. No red, orange, blue, gradients, shadows, or texture.

Constraints:
Landscape 16:9. Main mirrored subject occupies about 55%-65% of canvas width with generous white space. One comparison only. At most 8 short labels. No title in the top-left corner. Do not write the structure type on the image. The two vesting machines must look mechanically identical. Observers on the left understand the numeric amount; observers on the right see the public handle but cannot determine the balance. No open boxes, no transparent encrypted value, no keyhole revealing contents, no bridges, no app UI screenshots, no dense architecture diagram.
```
