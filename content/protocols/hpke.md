---
title: HPKE
description: Where post-quantum and hybrid key encapsulation fit into Hybrid Public Key Encryption.
alternate_urls: /rfc9180
---

[Hybrid Public Key Encryption](https://www.rfc-editor.org/rfc/rfc9180.html) (HPKE, RFC 9180) encrypts a message to a recipient's public key. [Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html) for [TLS](/tls-1.3/), [MLS](/mls/), and HPKE encryption for [JOSE](/jose/) and COSE build on it.

The key encapsulation methods (KEMs) in RFC 9180 are classical: `DHKEM(X25519, HKDF-SHA256)` ([X25519](/x25519/)) and the P-256, P-384 and P-521 variants. The HPKE KEM registry already lists [ML-KEM](/ml-kem/) and hybrid KEMs, but their specification, [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/), is still a working group draft.

## What to know

- **X-Wing is `MLKEM768-X25519`.** draft-ietf-hpke-pq asks to rename the `0x647A` entry, and [draft-irtf-cfrg-concrete-hybrid-kems](https://datatracker.ietf.org/doc/draft-irtf-cfrg-concrete-hybrid-kems/) says its construction "is identical to the X-Wing construction".
- **MLS:** [draft-ietf-mls-pq-ciphersuites](https://datatracker.ietf.org/doc/draft-ietf-mls-pq-ciphersuites/) uses these KEMs; it is with the IESG, telechat 2026-12-17.
- **RFC 9180 is being replaced** by [draft-ietf-hpke-hpke](https://datatracker.ietf.org/doc/draft-ietf-hpke-hpke/), in the RFC Editor queue.

## KEM identifiers

From the [IANA registry](https://www.iana.org/assignments/hpke/hpke.xhtml):

| KEM | Value |
|---|---|
| `ML-KEM-512`, `ML-KEM-768`, `ML-KEM-1024` | `0x0040` to `0x0042` |
| `MLKEM768-P256` | `0x0050` |
| `MLKEM1024-P384` | `0x0051` |
| X-Wing (`MLKEM768-X25519`) | `0x647A` |
