---
title: S/MIME and CMS
description: Where post-quantum encryption and signatures fit into S/MIME email and the Cryptographic Message Syntax.
alternate_urls: /cms, /s-mime
---

[S/MIME](https://www.rfc-editor.org/rfc/rfc8551.html) signs and encrypts email using the Cryptographic Message Syntax (CMS), which is also used for signed files and documents. Keys are certified by an [X.509](/x509/) certificate, today with [RSA](/rsa/) or [ECDSA](/ecdsa-p256/).

The IETF has standards for all the pieces: [ML-KEM](/ml-kem/) encryption ([RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html)), [ML-DSA](/ml-dsa/) ([RFC 9882](https://www.rfc-editor.org/rfc/rfc9882.html)) and [SLH-DSA](/slh-dsa/) ([RFC 9814](https://www.rfc-editor.org/rfc/rfc9814.html)) signatures, and composite ML-DSA ([RFC 10082](https://www.rfc-editor.org/rfc/rfc10082.html)), which pairs ML-DSA with a classical signature. Composite ML-KEM is in the RFC Editor queue. Library support has started, but no mail client has said it supports any of them.

## What to know

- **Public CAs can issue them:** [CA/Browser Forum SMC013](https://cabforum.org/2025/07/02/ballot-smc-013/), adopted 2025-08-22, lets public CAs issue ML-DSA and ML-KEM S/MIME certificates, not hybrid.
- **Mail clients:** Outlook, Apple Mail and Thunderbird state no post-quantum S/MIME support.

## Implementations

| Software | State | Detail |
|---|---|---|
| [OpenSSL](/openssl/) `cms` | {green}Supported | Signing with ML-DSA since 3.5.0 (2025-04-08); `KEMRecipientInfo` and ML-KEM since [3.6.0](https://github.com/openssl/openssl/blob/master/CHANGES.md) (2025-10-01) |
| [Bouncy Castle](/bouncy-castle/) | {green}Supported | KEMs in CMS since [Java 1.79](https://bouncycastle.org/resources/latest-nist-pqc-standards-and-more-bouncy-castle-java-1-79/) (2024-10-31); ML-DSA and SLH-DSA in CMS since [Java 1.81 and .NET 2.6.1](https://www.bouncycastle.org/resources/bouncy-castle-releases-java-1-81-and-c-net-2-6-1/) (2025-06-09) |
| [GnuPG](/gnupg/) `gpgsm` | {orange}In progress | ML-DSA signing and verification ([T8517](https://dev.gnupg.org/T8517)) and ML-KEM with ECC encryption ([T8541](https://dev.gnupg.org/T8541)) are listed for [2.5.25](https://github.com/gpg/gnupg/blob/master/NEWS), which is not released |
