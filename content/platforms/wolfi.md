---
title: Wolfi and Chainguard images
icon: chainguard
description: Package versions in the rolling Wolfi distribution, Chainguard's published OpenSSL algorithm tables, and FIPS image variants.
vendor: Chainguard
website: https://wolfi.dev/
alternate_urls: /chainguard
---

[Wolfi](https://wolfi.dev/) is the rolling Linux distribution that Chainguard builds its container images from.

Wolfi has hybrid key exchange by default for both TLS and SSH. Its `openssl` package is [3.6.5](https://packages.wolfi.dev/os/x86_64/APKINDEX.tar.gz) and a separate `openssl-4.0` package is 4.0.4, and on both [X25519MLKEM768](/x25519mlkem768/) is the default: [Chainguard marks it "First"](https://www.chainguard.dev/docs/chainguard/chainguard-os/openssl-3.6.md) (most preferred), with ML-DSA signatures on by default. OpenSSH is 10.6_p2, which defaults to `mlkem768x25519-sha256` and enables `ssh-mldsa44-ed25519`.

## What to know

- **First key share is classical.** `x25519` is the "Preshare" group, the group whose key share is sent in the first ClientHello.
- **Classical groups stay on.** `secp256r1`, `secp384r1`, `secp521r1` and `x448` are Default, and no setting that removes them is described.
- **FIPS images:** the FIPS provider 3.4 used with OpenSSL 3.6 lists no post-quantum groups or signatures. The [FIPS provider 3.6](https://www.chainguard.dev/docs/chainguard/chainguard-os/openssl-4.0.md), with OpenSSL 4.0, has hybrid and pure ML-KEM groups and ML-DSA, with `MLKEM1024` first.
- **Brainpool curves** were removed from the default OpenSSL 4.0 configuration on 2026-10-07 after "a report about Palo Alto Networks firewalls blocking connections advertising Brainpool groups".
