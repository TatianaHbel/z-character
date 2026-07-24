# The Protocol

A public blockchain that computes on values it is never allowed to read sounds like a contradiction. If no one can see a number, how does the network add it to another, check that it is large enough, or move it from one account to the next? Resolving that apparent contradiction is what the Zama Protocol does. How it does it is worth understanding, because it is the reason the products in this division are possible and the reason they are hard to copy.

The protocol lets a public blockchain compute on data that stays encrypted the entire time. A value can be stored, added to, compared, and moved while remaining unreadable to the public, to other users, and to Zama itself.

That sentence sounds modest and isn't. The interesting part is not that Zama hides data; plenty of things hide data. It is that it hides data without giving up anything else that made a public chain worth using.

## What everyone tries first, and why this is different

Wanting confidentiality onchain is not a new wish. It has just been expensive to grant, and the usual ways of granting it each cost something you would rather keep.

Zero-knowledge proofs let you prove a fact about hidden data without revealing the data, and they are excellent at it. But someone still has to *know* the data in order to prove things about it. A zero-knowledge system struggles to take two different users' secret values and compute a shared result over both, because no single party is allowed to see both.

Private or permissioned chains keep data confidential by walking away from the public network, and they take its open composability with them. The thing that made building onchain valuable, that anyone's contract can build on anyone else's in the open, is precisely what you lose.

Trusted hardware keeps data sealed inside a physical chip. That works until you ask who made the chip, and whether they kept a key, and who has access to it.

Zama's approach makes none of those trades. The data stays encrypted, a public and verifiable chain computes on it directly, and no single party anywhere holds a key that could open it; the ability to decrypt is split across independent parties, so unlocking a value takes a quorum and never a single actor. Encrypted, computable, public, verifiable, and openable by no one alone: that combination is the genuinely new thing here, and it is the answer to the question every partner and every skeptic eventually asks, which is "why not just use one of the others."

## What it looks like when it runs

The clearest way to feel the guarantee is to watch a single confidential transfer.

Alice sends an amount to Bob. Her balance, his balance, and the amount are all encrypted onchain. The network checks that Alice has enough to cover the transfer, subtracts it from her balance, and adds it to Bob's, and then the whole network agrees that this happened and that it was done correctly. At no point in any of that does a validator, an observer, or Zama see Alice's balance, Bob's balance, or the amount.

That single action is the whole protocol in miniature: a public network reached consensus on a transfer whose numbers none of its participants could read. The result is agreed and provably correct, and still unreadable. It is the shape of everything built on the protocol.
