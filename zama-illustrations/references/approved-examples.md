# Approved Examples - Hand-Drawn

Use these examples when a future request resembles the same concept, structure, or visual problem. Reuse the semantic decisions and QA lessons; vary the layout when the user asks for a new image.

## ERC-20 vs ERC-7984 Vesting

Approved image:
`assets/reference-images/erc20-vs-erc7984-vesting-comparison.png`

Why it works:
- The mirrored machines make the identical vesting mechanism clear.
- The ERC-20 side exposes `420,000 TKN` as a public readable amount.
- The ERC-7984 side shows a sealed yellow encrypted value plus `0x7A...9F`.
- Observer eyes and question marks distinguish visible-but-unreadable encrypted data.
- The beneficiary thought bubble shows local decryption without violating the sealed-box rule.
- The central Zami pulling the schedule lever makes Zami part of the mechanism.

Prompt used:

```text
Generate one standalone 16:9 horizontal article illustration.

Use the attached image as the canonical reference for Zami. Match the hand-drawn rounded-square yellow mascot: scratchy #FFD209 fill, chunky wobbly black brush outline, uneven black dot eyes, long thin stick arms, thin stick legs, blank deadpan expression. The yellow Zami must actively perform the central action, not decorate the page.

Visual DNA:
PURE WHITE background (#FFFFFF exactly - not gray, not off-white, not tinted). Minimalist hand-drawn black line art with real ink energy: wobbly, slightly ragged pen and brush lines with visible stroke texture, never vector-smooth, never clean digital lines. Lots of empty white space. Sparse handwritten English annotations in black, with occasional yellow highlight-marker emphasis only for confidential things. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Supporting cast:
All public observers and beneficiaries are the same rounded-square Zami silhouette drawn with black outline only and empty white fill: same dot eyes, same stick limbs, no yellow. No humans, no robots, no blobs, no animals, no different character designs.

Semantic color rule:
Bright yellow #FFD209 means confidential/encrypted. Encrypted values are sealed, opaque, solid-yellow boxes that are never shown open, transparent, or with visible contents. Public/plaintext values are black outline on white with readable text. Yellow is only for the one active Zami operator and sealed confidential values.

Theme:
Traditional public ERC-20 vesting vs confidential ERC-7984 vesting.

Structure type:
Before-after comparison.

Core idea:
The vesting mechanism and public verifiability are identical on both sides, but ERC-20 exposes the numeric balance to everyone while ERC-7984 stores only an encrypted handle publicly and lets only the beneficiary decrypt the real amount locally.

Composition:
Create a mirrored side-by-side comparison on one white page, divided by a simple hand-drawn vertical line. The two halves should have nearly identical vesting flows and machine shapes.

Center action:
Place the yellow Zami in the narrow center gutter, pulling a slightly ridiculous hand-drawn synchronization lever connected by thin lines to both vesting machines. Label this lever "same schedule". This proves both contracts behave identically.

Left half, ERC-20 public vesting:
Small handwritten top label: "ERC-20 public".
Draw a simple blockchain rail along the bottom as a loose chain of small black-outline blocks. On the rail sits a hand-drawn vesting smart contract box with a little clock doodle and the handwritten label "vesting". A release line goes from the vesting box to an outline beneficiary Zami. On the public ledger/release path, draw a white outlined note with the exact readable amount "420,000 TKN" in black. Around the value, draw three outline-only observer Zamis and three simple eye icons with dotted gaze lines pointing clearly to the readable amount. Add the short label "publicly visible".

Right half, ERC-7984 confidential vesting:
Small handwritten top label: "ERC-7984 confidential".
Draw the exact same blockchain rail, exact same vesting smart contract box, same clock doodle, same release line, and same outline beneficiary placement. On the public ledger/release path, replace the readable amount note with one sealed opaque yellow box. The box is closed, no lid, no window, no keyhole, no visible contents. Beside it, write the public encrypted handle "0x7A...9F" in black. Around it, draw three outline-only observer Zamis and three eye icons with dotted gaze lines pointing at the sealed yellow box; put small question marks near the eye icons. Above the right beneficiary only, draw a small hand-drawn thought bubble connected to that beneficiary, containing the exact text "420,000 TKN". Put the short label "local decrypt" next to that thought bubble.

Suggested elements:
mirrored vesting contracts / same release lever / blockchain rails / visible public amount / sealed yellow encrypted handle / observer eye icons / beneficiary thought bubble

English handwritten labels only:
"ERC-20 public" / "ERC-7984 confidential" / "vesting" / "420,000 TKN" / "0x7A...9F" / "publicly visible" / "local decrypt" / "same schedule"

Color use:
Black for line art, blockchain, machines, observers, eye icons, dotted gaze lines, and labels. Yellow #FFD209 only for Zami's body and the sealed confidential box on the ERC-7984 side. No yellow on the ERC-20 amount note. No red, no orange, no blue, no other colors.

Constraints:
Landscape 16:9. Main mirrored subject occupies about 55%-65% of the canvas with at least 35% blank white space. One comparison only. Keep labels short and handwritten. No title in the top-left corner. Do not write the structure type. Not a formal diagram, course slide, dense architecture chart, or app screenshot. The two vesting machines must look mechanically identical except for the visible ledger value. No open encrypted box, no transparent encrypted value, no keyhole revealing contents, no lock icon, no bridges.
```
