---
title: Messaging Layer Security (MLS)
description: The ciphersuites registered for MLS (RFC 9420) and the state of post-quantum and hybrid ciphersuite drafts.
---

Messaging Layer Security ([MLS](https://www.rfc-editor.org/rfc/rfc9420.html)) is the protocol for end-to-end encrypted group messaging defined in RFC 9420. A ciphersuite fixes the key exchange, signature and hash algorithms a group uses.

Every registered ciphersuite is classical. [The IANA registry](https://www.iana.org/assignments/mls/mls-ciphersuites.csv) lists seven (0x0001 to 0x0007), and the [mandatory-to-implement ciphersuite](https://www.rfc-editor.org/rfc/rfc9420.txt) is `MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`, which uses [X25519](/x25519/) and [Ed25519](/ed25519/). The draft [`draft-ietf-mls-pq-ciphersuites-08`](https://www.ietf.org/archive/id/draft-ietf-mls-pq-ciphersuites-08.txt) defines ML-KEM and hybrid ML-KEM ciphersuites. It's with the IESG but isn't an RFC yet, and nothing from it has been registered.

## Mitigation

There is no post-quantum MLS ciphersuite to turn on yet, so the choice is between the registered classical ones. RCS end-to-end encryption is built on MLS; see [RCS messaging](/rcs/).
