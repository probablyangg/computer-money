# my agent spent $18. years later, how do i prove i only let it spend $20?

*december 17, 2026*

say it’s friday and i ask an agent to buy me a train ticket home. one way, tonight, no more than $20. it finds one for $18.

now imagine i’d said $200 instead.

same train. same seat. same $18 receipt. there’s no way to tell which conversation we had by looking at the ticket.

## the other receipt

i went looking for the bit of paper with my limit on it.

[the agent payments protocol, or AP2](https://ap2-protocol.org/ap2/specification/), has a name for a signed record of permission. it’s a *mandate*. in one version of the flow, i sign off on the rules in advance. the agent signs the specific purchase it picked. someone checking the purchase can compare the two.

there’s a catch in the [section on disputes](https://ap2-protocol.org/ap2/specification/#dispute-evidence). it describes how to put the checkout and payment records together with their receipts and verify them. it leaves open who has to save them and how i get them back.

so here’s my first question for whoever builds the app. if i close my account, which of those records can i take with me?

## what if the signature gets old?

imagine the way i signed that permission becomes easy to fake ten years from now. someone produces a second file that says $200, dated the very same friday. both signatures check out under the old rules.

a date written inside a file is a claim. who else saw the file on friday?

[trusted timestamps](https://www.rfc-editor.org/rfc/rfc3161.html) are one answer. a separate service can attest that a fingerprint of the file existed by a certain time. [archivists have a way to renew that evidence](https://www.rfc-editor.org/rfc/rfc4998.html#section-1) while the old protection is still trustworthy. switch too late and it’s much harder to tell which copy came first.

that would help establish when the record existed. i’d still want to know what the app showed me when i agreed. i haven’t seen a requirement in AP2 for anyone to run that kind of archive.

## meanwhile, can the agent still pay?

some software can already [pay a coinbase checkout in usdc using x402](https://docs.cdp.coinbase.com/coinbase-business/checkout-apis/accept-x402-payments). that’s a separate payment example. the checkout distinguishes authorizing the money from finishing the payment.

on december 15, [a developer tried a related question on an ethereum test network](https://ethereum-magicians.org/t/relayed-token-signatures-after-migration-to-post-quantum-accounts-results-from-hegota-devnet-0/30787). if somebody else forwards a payment for a wallet that’s changed how it signs, will the software still accept it?

in the simulation, a version that understood only the old signature failed. a version modelled on usdc that could ask the wallet to check its own signature worked. the developer tried one test client and used a stand-in for the new cryptography. no real usdc moved. i’d love to see the same test with a real wallet and a checkout receipt.

what i want to be able to do is retire an old key so it can’t approve another ticket, and still show you exactly what it approved last friday.

[what did i give the agent in the first place?](../how-computers-use-money.md) · [why a valid signature can still leave a payment unfinished](a-payment-that-didnt-settle.md)
