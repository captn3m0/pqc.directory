---
title: Fedora
icon: fedora
description: Library versions and crypto-policies behaviour for post-quantum algorithms on Fedora Linux.
vendor: Fedora Project
website: https://fedoraproject.org/
---

[Fedora](https://fedoraproject.org/) is a community Linux distribution sponsored by Red Hat, and the upstream for RHEL. It sets cryptographic algorithms system-wide through `crypto-policies`.

Hybrid key exchange is the default for both TLS and SSH on the supported releases, Fedora 44 and 45. The [`DEFAULT` and `FUTURE` policies](https://gitlab.com/redhat-crypto/fedora-crypto-policies/-/tree/607cae9101e6b6fe119c1d3d254e32192c642d33/policies) list hybrid groups such as [X25519MLKEM768](/x25519mlkem768/) before the classical groups, and [ML-DSA](/ml-dsa/) signatures before ECDSA, EdDSA and RSA. OpenSSH defaults to `mlkem768x25519-sha256`, and 10.6p1 on Fedora 45 enables `ssh-mldsa44-ed25519`. Fedora 42 and earlier have it for SSH only.

{: .guidance }
> To disable the post-quantum algorithms system-wide, run [`update-crypto-policies --set DEFAULT:NO-PQ`](https://gitlab.com/redhat-crypto/fedora-crypto-policies/-/blob/607cae9101e6b6fe119c1d3d254e32192c642d33/update-crypto-policies.8.txt).

## What to know

- **The policy decides, not the library.** `NO-PQ` removes the ML-KEM groups and the ML-DSA, SPHINCS and FALCON signatures; its comment adds "May disappear with the next update." `TEST-PQ` adds pure ML-KEM and composite signatures and is "Not for production use."
- **You can't drop only classical.** No subpolicy removes classical groups while keeping hybrid ones.
- **FIPS** keeps the hybrid groups but deprioritises X25519MLKEM768 for OpenSSL and removes it for OpenSSH. The [`CNSA-1.0` policy](https://gitlab.com/redhat-crypto/fedora-crypto-policies/-/blob/607cae9101e6b6fe119c1d3d254e32192c642d33/crypto-policies.7.txt) has "no hybrid PQC".
- **Coming next:** [a Change proposal](https://fedoraproject.org/wiki/Changes/Post-Quantum_Cryptography_OpenPGP_Signatures) to sign release artifacts with ML-DSA-87+Ed448 targets Fedora Linux 48. It was not approved as of 2026-11-30.

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Fedora 45 | [4.0.3](https://bodhi.fedoraproject.org/updates/?packages=openssl&releases=F45&status=stable) | [10.6p1](https://bodhi.fedoraproject.org/updates/?packages=openssh&releases=F45&status=stable) | {green}default | {green}default (mlkem768x25519-sha256) |
| Fedora 44 | [3.5.9](https://bodhi.fedoraproject.org/updates/?packages=openssl&releases=F44&status=stable) | [10.2p1](https://bodhi.fedoraproject.org/updates/?packages=openssh&releases=F44&status=stable) | {green}default | {green}default (mlkem768x25519-sha256) |
| Fedora 43 (end of life) | [3.5.9](https://bodhi.fedoraproject.org/updates/?packages=openssl&releases=F43&status=stable) | [10.0p1](https://bodhi.fedoraproject.org/updates/?packages=openssh&releases=F43&status=stable) | {green}default | {green}default (mlkem768x25519-sha256) |
| Fedora 42 (end of life) | [3.2.6](https://bodhi.fedoraproject.org/updates/?packages=openssl&releases=F42&status=stable) | [9.9p1](https://bodhi.fedoraproject.org/updates/?packages=openssh&releases=F42&status=stable) | {red}no | {green}default (sntrup761x25519-sha512) |
