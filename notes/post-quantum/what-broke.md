# did ai really break the encryption my bank uses?

*december 17, 2026*

i’d like to know which of these things somebody managed to do. read my bank statement? pretend to be my bank? sign a transfer as me?

i haven’t found a public demonstration of any of those things from the discoveries in this month’s headlines. here’s [the letter the bank of canada sent payment providers today](https://www.bankofcanada.ca/2026/12/letter-to-industry-preparing-for-threats-to-widely-used-cryptographic-methods/). it says the findings don’t establish a practical break. it also asks providers how soon they can test upgrades with each other.

how do both of those make sense?

## three stories i had to pull apart

- **the rumour.** an ai lab had supposedly cracked rsa-2048, one widely used form of public-key cryptography. the [december 9 sans panel recap](https://www.sans.org/blog/dont-panic-dont-dismiss-dont-delay-key-takeaways-sans-ai-encryption-urgent-advisory) found no public evidence to back that specific claim.
- **the published maths.** on november 30, anthropic published theoretical work with [machine-checkable proofs](https://blog.cloudflare.com/pq-is-still-safe/). the [uk’s national cyber security centre](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) examined what it meant for two new standards. [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) helps two computers agree on a secret. [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) lets them sign and check messages. the centre found no practical threat to either from this work.
- **the private findings.** on december 5, [openai and anthropic said](https://openai.com/index/joint-statement-recent-advances-cryptography/) they’d separately found mathematical weaknesses in some existing cryptography and told the us government. they said these findings were unrelated to the november papers and didn’t affect the new standards. they didn’t name the affected systems. i can’t trace those findings to rsa or to my bank from what they published.

there’s a real argument about who gets to check the work. the labs say they’re restricting access to limit misuse. [a group of cryptographers](https://cryptography-letter.ai/) wants independent researchers to have access to the models under narrower safeguards. i can verify what each side said. the private results are still private.

## what did somebody actually prove?

here’s one proof i found easier to understand. [amazon researchers](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) took the instructions a computer actually runs and checked that they do what the written rules for the cryptography say they should do.

now imagine those rules are perfect and the app asks for a signature on $200 when the screen showed me $20. the computer could follow every rule in that proof and i’d still be out $180.

## where did the quantum computer come in?

it didn’t have to. a better mathematical idea and a more powerful machine are two different reasons to rethink the security of an old system.

a sufficiently capable quantum computer could threaten some of the ways we establish secrets and sign instructions. [post-quantum cryptography](https://www.cyber.gc.ca/en/guidance/preparing-your-organization-quantum-threat-cryptography-itsap00017) is a set of replacements designed to resist that possibility. my perfectly ordinary phone can run them.

one result i can actually point to is [an experiment on google’s willow chip](https://www.nature.com/articles/s41586-024-08449-y). the researchers kept a piece of quantum information alive for about 2.4 times as long as their best individual component could manage. that’s a measurement of memory. [the bank of england’s november review](https://www.bankofengland.co.uk/financial-stability-report/2026/november-2026) still put a machine capable of breaking the cryptography in question in the future.

## so why hurry?

imagine someone kept a recording of an encrypted conversation with my bank. if the protection on that conversation gives way years from now, i can’t recall the recording. changing the way we connect tomorrow only helps with tomorrow’s conversations. my old pay, address and the name of the clinic i paid might still matter to me.

that’s one reason [nist can stand by the new standards and want a faster switch](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) in the same statement.

what would i want my bank to tell me first? probably which details of a transfer travel through the most companies, and how long i’d mind somebody knowing them.

[what happened when central banks tried a new signature?](a-payment-that-didnt-settle.md) · [what about the keys to my bitcoin?](old-wallets.md)
