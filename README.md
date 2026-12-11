![SealMind](banner.png)

### Private AI chat and API. Sealed end to end.

Your message is encrypted in your browser and only opens inside a verified GPU enclave.
Not us, not the cloud, not the relay in between.

> **Status: prototype, not live yet.** The website at [sealmind.tech](https://sealmind.tech) shows demo data.
> We'll announce the beta when it really works.

#### How it's built

- **Browser sealing.** Requests are encrypted to the enclave's attested key (HPKE, ML-KEM768 + X25519 when the enclave offers it).
- **Attestation first.** The browser checks a signed hardware report before anything is sent.
- **Blind relay.** Our relay forwards ciphertext and adds the provider API key. It can't read prompts or answers, and it doesn't store them.
- **Safety inside the enclave.** A safety model checks answers where the words are. Only a strike count leaves.
- **Prepaid, on chain.** Top up an exact ETH amount on Robinhood Chain, signed in your own wallet. Withdraw what you don't use.

#### Honest limits

Confidential computing lowers risk, it doesn't remove it. AI answers can be wrong.
Read the [draft terms](https://sealmind.tech/terms).

#### Contact

hello@sealmind.tech
