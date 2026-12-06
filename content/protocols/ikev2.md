---
title: IKEv2 and IPsec
description: Where post-quantum algorithms fit into IKEv2, the key exchange protocol for IPsec.
alternate_urls: /ipsec, /ike
---

IKEv2 is the protocol that sets up the keys for IPsec tunnels. It negotiates a key exchange method and authenticates the two peers.

The framework for combining key exchanges is a standard, but the post-quantum algorithms are still drafts. [RFC 9370](https://www.rfc-editor.org/rfc/rfc9370.html) (May 2023) lets peers run more than one key exchange and combine them. [ML-KEM](/ml-kem/) has method numbers 35 to 37, defined by [draft-ietf-ipsecme-ikev2-mlkem-09](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/09/). Post-quantum signatures for authentication are in [draft-ietf-ipsecme-ikev2-pqc-auth-12](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-pqc-auth/), in the RFC Editor queue.

## What to know

- **A hybrid is two exchanges,** not one combined method as in TLS: a classical key exchange followed by one or more additional ones over `IKE_INTERMEDIATE`, for example group 20 with `ml-kem-768`.
- **Pre-shared keys:** [RFC 8784](https://www.rfc-editor.org/rfc/rfc8784.html) (June 2020) mixes a pre-shared key into the exchange so it resists a quantum computer, without any post-quantum algorithm.
- **The initiator decides:** a responder that accepts both a classical-only and a hybrid proposal uses whichever the initiator proposes. [Downgrade prevention](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-downgrade-prevention/) is in the RFC Editor queue.

## Method numbers

| Method | Number | Status |
|---|---|---|
| `ml-kem-512` | 35 | [draft-ietf-ipsecme-ikev2-mlkem-09](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/09/) (2026-07-05) |
| `ml-kem-768` | 36 | {orange}same draft |
| `ml-kem-1024` | 37 | {orange}same draft |
