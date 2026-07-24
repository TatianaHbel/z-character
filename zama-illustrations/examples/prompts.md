# Example Prompts

Minimal prompts used to produce the showcase images in `images/`. Note what's *not* in
them: no character description, no style, no colors — the skill supplies all of that.

## 01 — Transaction privacy

```text
Use the zama-illustrations skill. I need one illustration explaining that on Zama,
everyone can see that a transaction happened, but nobody can see the amounts.
```

## 02 — Shielding

```text
Use the zama-illustrations skill. Illustrate: a public ERC-20 token gets wrapped into
its confidential version, and can be unwrapped back — all on the same chain.
```

## 03 — FHE computation

```text
Use the zama-illustrations skill. Illustrate: with FHE you can compute on encrypted
data without ever decrypting it.
```

Saved example: `images/03-fhe-encrypted-compute.png` — a confidential transfer computed
end-to-end on sealed boxes (Alice balance / amount / Bob balance in, new balances out),
with the consensus press working on a closed box and outline-Zamis auditing from outside.
A reference-quality output: supporting cast, sealed-box law, yellow semantics, and label
economy all hold.

Actual prompt used: the skill was given the full "The Protocol" article excerpt (saved in
`inputs/the-protocol-excerpt.md`) with the invocation `Use the zama-illustrations skill.
I need one illustration explaining: <article>`. The skill distilled ~600 words into the
article's own anchor scene — the Alice→Bob confidential transfer — on its own. That's the
digest step working: give it real content, not scene descriptions.

## Iterations log (`iterations/`)

- `v1-transaction-privacy-first-test.png` — first-ever output of the skill (July 2026).
  What it got right: canonical metaphor (transparent public pipe, sealed yellow boxes),
  boxes stayed closed, label economy. What it exposed: invented generic observer
  characters (fixed with the outline-Zami supporting-cast rule), tinted background and
  too-clean lines (fixed with hardened style rules in the prompt template). Kept as
  evidence that the skill converges by fixing files, not by hand-tweaking images.
