---
title: Secretive
description: macOS SSH agent that keeps keys in the Secure Enclave; pure ML-DSA-65 and ML-DSA-87 keys since 3.0.0, no hybrid key type yet.
vendor: Max Goedjen
website: https://github.com/maxgoedjen/secretive
purl: pkg:github/maxgoedjen/secretive
---

[Secretive](https://github.com/maxgoedjen/secretive) is a macOS SSH agent that keeps its keys in the Secure Enclave. Key exchange is [left to the SSH client and server](https://man.openbsd.org/ssh-agent.1); see [OpenSSH](/openssh/).

[Secretive 3.0.0](https://github.com/maxgoedjen/secretive/releases/tag/v3.0.0) (2025-09-14) added pure [ML-DSA](/ml-dsa/) keys, ML-DSA-65 and ML-DSA-87, created in the Secure Enclave. They work on macOS 26 or later only. ECDSA P-256 is still the main key type. The hybrid [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) isn't supported, because the maintainer says the Secure Enclave has no ML-DSA-44 and no Ed25519.

{: .blocked }
> A pure `ssh-mldsa-65` or `ssh-mldsa-87` key cannot authenticate to a server until its OpenSSH accepts that key type; the OpenSSH 10.6 release lists only the hybrid `ssh-mldsa44-ed25519`.

{: .progress }
> 2026-12-05: "Starting with Secretive 4.1 ... `ssh-mldsa87-p384` ... will be the new default secret type"; no release date is published.

## What to know

- **Creating an ML-DSA key:** create a new secret in the app on macOS 26 or later and choose ML-DSA-65 or ML-DSA-87. On earlier macOS [the source marks these types unavailable](https://github.com/maxgoedjen/secretive/blob/5acd1b6fba316f131e8e5f0244d4e370e5626a6f/Sources/Packages/Sources/SecureEnclaveSecretKit/SecureEnclaveStore.swift#L171-L186) with the reason "macOS update required".
- **Coming in 4.1:** the minimum macOS rises to 26, and P-256, ML-DSA-65 and ML-DSA-87 "will possibly be removed entirely in a future version", per [discussion 891](https://github.com/maxgoedjen/secretive/discussions/891).
- **Latest release:** [4.0.1](https://github.com/maxgoedjen/secretive/releases/tag/v4.0.1) (2026-12-04) needs macOS 15.0.0 or later and changes no key type.
