# how did a payment pass a post-quantum signature check and still go nowhere?

*december 17, 2026*

i’d have called the experiment a success halfway through.

in [project leap](https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems.pdf#page=13), central banks tried a new way to sign a message asking for money to move between accounts. they used a test version of t2, a system banks use to settle payments in euros. no customer’s money was at stake.

[page 21](https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems.pdf#page=21) is where it gets good.

- send a message signed with an unknown key. the gateway turns it away.
- sign it with the right key. the gateway checks the signature and lets the message through.
- try to finish the transfer. it stops.

the team expected that last bit. they’d given the gateway the key it needed to check the signature directly. another part of t2 relied on a central register of certificates, records that tie a key to a participant. the matching certificate wasn’t there.

so the system could answer *does the signature on this message check out?* and still be missing something it needed to make the balance change final. that last step is what people mean by settlement.

## couldn’t they check the old and new signatures together?

[the software they had](https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems.pdf#page=18) could check just one kind of signature at a time on the header of that message. that put a surprisingly ordinary constraint on what the team could try.

there’s a number in the report i nearly misread. checking the new signature took an average of about 210 milliseconds against 28 for the old one. [they timed one part of the test](https://www.bis.org/publications/project-leap-phase-2-quantum-proofing-payment-systems.pdf#page=20), using software keys. i still don’t know how long a transfer between two live banks would take.

## what if my connection is already post-quantum?

say i’m a shop sending payment details to stripe. we need a way to agree on a secret so someone recording our conversation can’t read it later. [one standard for doing that](https://datatracker.ietf.org/doc/html/rfc10024) combines an existing method with a post-quantum one. that’s what *hybrid* means here.

[stripe’s december 15 update](https://stripe.com/pqc) says it’s doing this for some traffic. the target for compatible clients connecting to its dashboard and api is december 31, 2026. scroll down to connections with partners and to digital signatures. both have a 2031 target.

so i can have a private conversation with stripe and still know very little about who can sign the next instruction or whether the next bank can process it.

[the bank of canada asked payment providers today](https://www.bankofcanada.ca/2026/12/letter-to-industry-preparing-for-threats-to-widely-used-cryptographic-methods/) to look at when they can test with the companies on the other end.

the test i’d like to see next is a refund. i paid you before either of us upgraded. you’re sending it back after only one of us has. what do you need to keep from the original payment?

[why keep an encrypted recording?](what-broke.md) · [which receipt would i need in a dispute?](the-missing-receipt.md)
