---
title: Mbed TLS
description: TLS and X.509 library for embedded systems, with its cryptography in the TF-PSA-Crypto project.
vendor: Mbed TLS project
website: https://github.com/Mbed-TLS/mbedtls
purl: pkg:github/Mbed-TLS/mbedtls
alternate_urls: /mbed-tls, /mbed
---

[Mbed TLS](https://github.com/Mbed-TLS/mbedtls) is a TLS and X.509 library for embedded systems. Its cryptography lives in the TF-PSA-Crypto project.

No release does post-quantum key agreement or authentication in TLS. TF-PSA-Crypto has [ML-DSA](/ml-dsa/)-87 at the PSA driver dispatch layer, but it's experimental, off by default and "is not yet exposed to applications". It isn't used for TLS or [X.509](https://github.com/Mbed-TLS/TF-PSA-Crypto/releases/tag/tf-psa-crypto-1.3.0).

[ML-KEM](/ml-kem/) has been requested, and [the roadmap](https://mbed-tls.readthedocs.io/en/latest/project/roadmap/) lists "ML-KEM Support" under "Future".

## Mitigation

There is no post-quantum setting to turn on in Mbed TLS. A product that needs hybrid key agreement can build against a different TLS library, such as [wolfSSL](/wolfssl/) or [OpenSSL](/openssl/) 3.5 or later.
