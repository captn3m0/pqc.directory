---
title: Apple Secure Enclave
description: Key types the Secure Enclave can generate and use through the Security framework and CryptoKit, with ML-KEM and ML-DSA from OS version 26.0.
vendor: Apple
website: https://developer.apple.com/documentation/cryptokit/secureenclave
alternate_urls: /sep
---

The [Secure Enclave](https://developer.apple.com/documentation/cryptokit/secureenclave) is the separate processor in Apple devices that generates and holds private keys so that apps can use them without reading them.

Post-quantum keys are available through CryptoKit. Its `SecureEnclave` has had `P256` since iOS 13.0 and macOS 10.15, and added `MLKEM768`, `MLKEM1024`, `MLDSA65` and `MLDSA87` in [26.0](https://developer.apple.com/documentation/cryptokit/secureenclave/mlkem768) on every platform. These are pure [ML-KEM](/ml-kem/) and [ML-DSA](/ml-dsa/) types. There's no hybrid type, though Apple says the ML-DSA API ["can be used to build post-quantum hybrid signatures at the application code level"](https://developer.apple.com/documentation/cryptokit/secureenclave). Apple doesn't document a setting to disable P-256 keys, because the app chooses the type.

{: .blocked }
> The Security framework article says the Secure Enclave "works only with NIST P-256 elliptic curve keys"; no [ML-KEM or ML-DSA `SecKey` type is documented](https://developer.apple.com/documentation/security/item-attribute-keys-and-values).

## What to know

- **Check first:** `SecureEnclave.isAvailable` reports whether the device supports Secure Enclave access. For the Security framework, ["Only iOS devices with an A7 or later processor, or a Mac with the Touch Bar and Touch ID or with an M1 or later processor support this feature."](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)
- **Keys are made inside it.** "Can't encode preexisting keys. You must use the Secure Enclave to create the keys."
- **Missing types:** the `SecureEnclave` namespace lists no ML-DSA-44, no X-Wing type, no [P-384 and no Curve25519 type](https://developer.apple.com/documentation/cryptokit/secureenclave), although WWDC25 says X-Wing and ML-DSA "both ... have Secure Enclave support".
- **Passkeys and App Attest:** Apple's [passkeys page](https://developer.apple.com/documentation/authenticationservices/supporting-passkeys) names no algorithm, and App Attest keys are stored in the Secure Enclave with [no algorithm named](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity).
