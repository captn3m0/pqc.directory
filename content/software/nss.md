---
title: NSS
icon: mozilla
description: Network Security Services, the cryptographic library from Mozilla used by Firefox and many Linux tools.
vendor: Mozilla
website: https://firefox-source-docs.mozilla.org/security/nss/index.html
purl: pkg:generic/nss
---

[NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html), short for Network Security Services, is Mozilla's cryptographic library. Firefox and many Linux tools use it.

The hybrid group [X25519MLKEM768](/x25519mlkem768/), which NSS calls `mlkem768x25519`, has been the default since [3.118](https://firefox-source-docs.mozilla.org/security/nss/releases/nss_3_118.html) (2025-11-18): "Make mlkem768x25519 the default." That release also added the hybrids `secp256r1mlkem768` and `secp384r1mlkem1024`, which are in the default group table, and [ML-DSA](/ml-dsa/) signing and verification. ML-DSA schemes need a PKCS#11 token providing `CKM_ML_DSA`.

The pure `MLKEM1024` group, added in [3.126](https://firefox-source-docs.mozilla.org/security/nss/releases/nss_3_126.html) (2026-07-17), is off by policy.

To leave only the hybrid group, pass only `ssl_grp_kem_mlkem768x25519` to [`SSL_NamedGroupConfig`](https://hg-edge.mozilla.org/projects/nss/raw-file/d6f3ac908ea8f1c9f82ad4d18e0caf8b88120ce6/lib/ssl/ssl.h).
