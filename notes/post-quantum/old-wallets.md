# my wallet says it’s quantum-ready. does that mean my bitcoin is too?

*december 17, 2026*

in [a hardware wallet q&a](https://www.reddit.com/r/TREZOR/comments/1sl45rb/got_questions_about_quantum_computing_and_crypto/), someone imagined pulling out a wallet they hadn’t touched in years. if the cryptography ever gave way, would they still have time to move their bitcoin?

i like this question because leaving the wallet in a drawer for years was pretty much the plan.

## two signatures, one little device

take [trezor’s safe 7](https://trezor.io/guides/trezor-devices/trezor-fundamentals/what-does-quantum-ready-mean). trezor says its post-quantum protection covers startup, software updates and authenticating the device.

when the wallet installs an update, it checks a signature. *did the people who make this device approve this software?*

when i send bitcoin, the network checks whether i’ve satisfied the rules for spending those coins. for a simple payment that includes checking a signature from me. *did the right key approve this payment?*

i could have the very latest protection on the first check and still be using the old kind of signature for the second. it’s the network that has to agree on what it will accept.

## didn’t somebody already win a bitcoin with a quantum computer?

somebody won a bitcoin. what the quantum computer contributed is disputed. the part i missed was whose bitcoin it was.

[project eleven put up one bitcoin](https://www.projecteleven.com/blog/project-eleven-awards-1-btc-q-day-prize-for-largest-quantum-attack-on-elliptic-curve-cryptography-to-date) as a prize for a deliberately tiny cryptography challenge. even if you set aside [the debate over the experiment](https://protos.com/project-eleven-paid-a-quantum-prize-for-a-random-number-generator/), the organiser paid the winner. nobody had to open a stranger’s wallet.

## what happens to the people who never hear about an upgrade?

[bitcoin contributors wrote on december 3](https://groups.google.com/g/bitcoindev/c/5f2hUqD60ic) that they aimed to have proposals drafted by the end of january. that’s a date for putting ideas in front of people. there’s no general deadline in that letter for me to move my coins.

two questions keep getting wrapped together. can bitcoin offer a new way to spend? should it ever stop honouring the old one?

[one draft](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) would eventually restrict old signatures and offer another way to establish a claim. people worry that keeping the old rules forever could someday let a stranger spend the money. retiring them could also lock out a perfectly legitimate saver. [the bankless conversation around 51:59](https://www.bankless.com/podcast/bitcoin-s-next-steps-new-signatures-freezing-coins-bigger-blocks-rob-hamilton) gets to the part i’m stuck on.

how do you tell the difference between somebody who lost their keys ten years ago and somebody who promised themselves they wouldn’t touch the money for twenty?

## and the usdc in the same wallet?

[circle’s march 31, 2027 target](https://www.circle.com/blog/circles-post-quantum-readiness-targets) covers its most sensitive keys, including ones used to issue tokens and manage funds in custody. i have a different key for the dollars i hold myself. [ethereum’s wallet faq](https://pq.ethereum.org/faq/) says the current proposals leave that switch to wallets and account owners.

a scammer can get here first. [trezor support confirmed a fake quantum upgrade email](https://forum.trezor.io/t/phishing-scam-action-required-post-quantum-encryption/23860) back in july 2025. i’d check the maker’s own site directly and leave any unsolicited upgrade link alone.

[what actually broke?](what-broke.md) · [will an app still accept my new signature?](the-missing-receipt.md)
