---
title: ssh-mldsa44-ed25519
description: Composite SSH signature algorithm combining ML-DSA-44 and Ed25519.
alternate_urls: /mldsa44-ed25519
---

`ssh-mldsa44-ed25519` is a signature algorithm and key type for [SSH](/ssh/) that combines [ML-DSA-44](/ml-dsa/) with [Ed25519](/ed25519/). It is for authentication (host keys, user keys, SSH certificates), not key exchange.

It is hybrid, defined by [draft-ietf-sshm-composite-sigs-00](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/00/) (2026-08-21), which is not yet an RFC. The name is registered in [the IANA SSH public key algorithm registry](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) against that draft. Implementations: [OpenSSH](/openssh/).

## What to know

- **Size:** a public key is 1344 bytes and a signature 2484 bytes, one ML-DSA-44 signature followed by one Ed25519 signature.
- **Sibling:** the same draft registers `ssh-mldsa87-p384` (ML-DSA-87 with ECDSA P-384).
- **Not the same as `ssh-mldsa-44`:** the registry also lists the non-composite key types `ssh-mldsa-44`, `ssh-mldsa-65` and `ssh-mldsa-87`, [registered against](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) `draft-sfluhrer-ssh-mldsa-08`.
- **Services:** [GitLab.com](/gitlab/ssh/) uses it for its host key and accepts it for user keys, [since 2026-12-18](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/).
