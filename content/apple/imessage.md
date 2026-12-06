---
title: iMessage PQ3
icon: imessage
description: What the PQ3 protocol protects in iMessage, which algorithms it uses, and since which OS version.
vendor: Apple
website: https://security.apple.com/blog/imessage-pq3/
alternate_urls: /pq3
---

[iMessage](https://security.apple.com/blog/imessage-pq3/) is Apple's messaging service, and PQ3 is the protocol that encrypts its conversations between Apple devices.

Apple [deployed PQ3](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) in iOS 17.4, iPadOS 17.4, macOS 14.4 and watchOS 10.4. It sets up and periodically renews keys with a hybrid of a P-256 key and an [ML-KEM](/ml-kem/) key; Apple writes Kyber-1024 for registered keys and Kyber-768 for ratchets. "iMessage conversations between devices that support PQ3 are automatically ramping up to the post-quantum encryption protocol", and Apple doesn't document a user-facing setting. Messages are still signed with classical [ECDSA P-256](/ecdsa-p256/).

## What to know

- **Rekeying:** at launch the Kyber ratchet ran "approximately every 50 messages" and at least every 7 days, with later updates able to raise the frequency.
- **Signatures stay classical.** Apple says attacks on authentication "cannot be performed in a Harvest Now, Decrypt Later scenario", and on 2024-02-21 said "we will continue to assess the need for post-quantum authentication", with [no date](https://security.apple.com/blog/imessage-pq3/).
- **Message payloads** use AES-CTR with a 256-bit key, which is not affected.
