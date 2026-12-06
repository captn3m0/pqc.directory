---
title: wolfSSL
description: Embedded-focused TLS and cryptography library from wolfSSL Inc.
vendor: wolfSSL
website: https://www.wolfssl.com/
purl: pkg:github/wolfssl/wolfssl
---

[wolfSSL](https://www.wolfssl.com/) is a TLS and cryptography library from wolfSSL Inc, aimed at embedded systems.

[ML-KEM](/ml-kem/) has been built by default since 5.9.1 (2026-04-08), and the current configure script also enables the hybrid groups [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/). Pure ML-KEM groups need `--enable-tls-mlkem-standalone`. [ML-DSA](/ml-dsa/) and [SLH-DSA](/slh-dsa/) in TLS 1.3 are off in a default build. SLH-DSA in TLS 1.3 arrived in 5.9.4 (2026-09-25).

At run time, call `wolfSSL_CTX_set1_groups_list(ctx, "X25519MLKEM768:SecP256r1MLKEM768:SecP384r1MLKEM1024")` to offer only the hybrid groups. A build with no RSA, ECC or DH is supported from 5.9.4.
