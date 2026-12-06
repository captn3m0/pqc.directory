---
title: s2n-tls
icon: amazonaws
description: TLS implementation from Amazon Web Services, built on AWS-LC for post-quantum support.
vendor: Amazon Web Services
website: https://github.com/aws/s2n-tls
purl: pkg:github/aws/s2n-tls
alternate_urls: /s2n
---

[s2n-tls](https://github.com/aws/s2n-tls) is Amazon Web Services' TLS implementation. It relies on [AWS-LC](/aws-lc/) for its post-quantum algorithms.

When built with AWS-LC, the default policy has offered the hybrid groups [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/) in TLS 1.3 since [v1.6.0](https://github.com/aws/s2n-tls/releases/tag/v1.6.0) (2025-10-30). [ML-DSA](/ml-dsa/) works in `default_pq` but not `default`, and pure ML-KEM-1024 only in the CNSA 2.0 policies.

To drop classical key exchange, select the `cnsa_2` policy (`20260219`), which requires pure ML-KEM-1024 and ML-DSA-87. No built-in hybrid-only policy turned up.
