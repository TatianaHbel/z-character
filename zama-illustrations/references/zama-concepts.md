# Zama Concepts — Canonical Visual Metaphors

This is the reference the original skill doesn't have: a shared dictionary so that everyone's illustrations of Zama concepts stay consistent. Reuse these metaphors when the concept appears; invent freely for everything else.

**The one convention underneath all of them: yellow = confidential.** Encrypted values are sealed, opaque, solid-yellow boxes. Public/plaintext values are black-outline objects on white. Sealed boxes are NEVER drawn open.

## Core dictionary

| Concept | Canonical metaphor |
|---|---|
| Plaintext value / ERC-20 | Simple black-outline coin or note, contents visible ("$420", "amount") |
| Ciphertext / encrypted value | Sealed solid-yellow box, slightly wobbly, no window, no lock icon needed — opacity IS the security |
| Shielding (wrap → ERC-7984) | A small hand-cranked wrapping machine: coin goes in one side, sealed yellow box comes out the other. Zami cranks |
| Unshielding | The same machine run in reverse; Zami reads the manual upside down |
| Homomorphic computation (FHE) | A machine that takes two sealed yellow boxes and outputs one sealed yellow box — arithmetic happens *through* the closed lids. Label the output, never the contents |
| Encrypted balance | A ledger or scale where every entry is a small sealed yellow box; only the owner's row has a tiny keyhole-shaped viewing slot |
| Public totals / public vault | A big vault with a display showing only the aggregate ("only total shown") while individual sealed boxes sit inside, uncounted by onlookers |
| Sealed-bid auction | Zamis dropping identical sealed yellow boxes into a slot machine; one lamp lights up for the winner; losing boxes slide out still sealed |
| Threshold decryption / KMS | Several Zamis at a long console, each turning one key simultaneously; any single key alone does nothing |
| Access control / ACL | A velvet rope + clipboard; Zami checks a list before letting a sealed box through |
| Compliance hooks | An inspector Zami stamping "OK" on sealed boxes as they pass on a conveyor — checking rules without opening anything |
| Confidential Token Registry | A card-catalog drawer where each card pairs a coin sketch with its sealed-box counterpart (USDT ↔ cUSDT) |
| TVS (Total Value Shielded) | A warehouse of stacked sealed yellow boxes; Zami updates a tally board with just one number |
| Quantum resistance | A tiny menacing "quantum" critter bouncing off a wall built as a lattice grid; Zami leans on the wall, unbothered |
| "HTTPS for public blockchains" | Two Zamis exchanging sealed boxes through a transparent public pipe; everyone can see boxes move, nobody can see inside |
| Public ERC-20 vs confidential ERC-7984 vesting | Mirrored vesting machines on matching blockchain rails: public side exposes a readable amount note to observer eyes; confidential side stores a sealed yellow box plus public handle, with confused observer eyes and a beneficiary-only local-decrypt thought bubble |
| Same chain, no bridging | Everything happens on one continuous ground line — never draw a bridge between islands for shield/unshield |
| Onchain / offchain split | A horizon line: chain stuff on the ground, coprocessor machinery as a shed just below, connected by a chute |

## Usage rules

- One metaphor per image. If an article covers shielding AND the registry, that's two illustrations.
- These metaphors are starting points, not rigid templates — vary the scene, Zami's task, and composition each time so no two illustrations look copy-pasted.
- Accuracy beats comedy: if a metaphor implies something cryptographically wrong (opening a box, a bridge between chains, a partial peek), fix the metaphor, not the caption.
- When an article introduces a concept not listed here and a good metaphor emerges, add it to this file — the dictionary is meant to grow.
