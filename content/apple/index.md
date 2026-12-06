---
title: Apple
icon: apple
description: Hybrid TLS key agreement on Apple operating systems since version 26, iMessage PQ3 since 2024, and CryptoKit ML-KEM and ML-DSA APIs.
vendor: Apple
website: https://support.apple.com/guide/security/welcome/web
---

Apple's [platform security documentation](https://support.apple.com/guide/security/welcome/web) describes how iOS, iPadOS, macOS, watchOS, tvOS and visionOS protect data, including their network connections, messaging and developer cryptography APIs.

Apps that use URLSession or the Network framework advertise hybrid [X25519MLKEM768](/x25519mlkem768/) by default in [TLS 1.3](https://support.apple.com/en-us/122756) from iOS 26, iPadOS 26, macOS Tahoe 26 and visionOS 26. iMessage has used [PQ3](https://security.apple.com/blog/imessage-pq3/), a hybrid of P-256 and ML-KEM, since iOS 17.4 and macOS 14.4, but its signatures are still classical [ECDSA P-256](/ecdsa-p256/). Developers get ML-KEM and [ML-DSA](/ml-dsa/) APIs in [CryptoKit](https://developer.apple.com/documentation/cryptokit/mlkem768). Apple doesn't document post-quantum certificates in TLS or a setting to turn off classical key agreement.

## What to know

- **Other system connections:** [Apple's summary](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) lists quantum-secure encryption in the native VPN client and IKEv2 APIs in iOS 26 and the other 26 releases, upgraded SSH key exchange in macOS 26, and ML-KEM key exchanges between iPhone and Apple Watch in iOS 26 and watchOS 26, without naming algorithms. See [IKEv2](/ikev2/) and [SSH](/ssh/).

## Pages

- [Apple platforms](/apple/platforms/): TLS in URLSession and the Network framework, and CryptoKit
- [iMessage](/apple/imessage/): PQ3
- [Secure Enclave](/apple/secure-enclave/): key types

## Proofs

```proof
apple-https
```
