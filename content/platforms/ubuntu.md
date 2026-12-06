---
title: Ubuntu
icon: ubuntu
description: Which OpenSSL, OpenSSH, GnuTLS and NSS versions each Ubuntu release ships, and what that means for hybrid key agreement.
vendor: Canonical
website: https://ubuntu.com/
---

[Ubuntu](https://ubuntu.com/) is a Debian-based Linux distribution from Canonical, with a new release every six months and long-term support releases every two years.

Ubuntu 26.04 LTS is the first long-term support release with hybrid key exchange by default for both TLS and SSH: [OpenSSL 3.5.5](https://packages.ubuntu.com/resolute/openssl) defaults to [X25519MLKEM768](/x25519mlkem768/) and [OpenSSH 10.2p1](https://packages.ubuntu.com/resolute/openssh-client) to [mlkem768x25519-sha256](/mlkem768x25519-sha256/). Ubuntu 24.04 LTS has it for SSH only, with [sntrup761x25519-sha512](/sntrup761x25519-sha512/), and 22.04 LTS lists the SSH hybrid but doesn't prefer it.

{: .blocked }
> [Canonical wrote](https://discourse.ubuntu.com/t/post-quantum-support-in-the-upcoming-26-04-lts/76840) on 2026-02-28 that there were "no plans to backport PQ algorithms to Noble", so 24.04 stays on its current algorithms.

## What to know

- **TLS on 24.04 and 22.04 is classical.** They ship OpenSSL 3.0.13 and 3.0.2. A `curl` run on 24.04 against `pq.cloudflareresearch.com` negotiated `X25519`; on 25.10 it negotiated `X25519MLKEM768`.
- **No system-wide policy.** Settings are per library: `Groups` for [OpenSSL](/openssl/), `KexAlgorithms` for [OpenSSH](/openssh/).
- **Hybrid signature keys:** OpenSSH 10.5p1 on 26.10 predates 10.6, which enables `ssh-mldsa44-ed25519`.

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Ubuntu 26.10 (stonking) | [4.0.3](https://packages.ubuntu.com/stonking/openssl) | 10.5p1 | {green}default | {green}default (mlkem768x25519-sha256) |
| Ubuntu 26.04 LTS (resolute) | [3.5.5](https://packages.ubuntu.com/resolute/openssl) | [10.2p1](https://packages.ubuntu.com/resolute/openssh-client) | {green}default | {green}default (mlkem768x25519-sha256) |
| Ubuntu 24.04 LTS (noble) | [3.0.13](https://packages.ubuntu.com/noble/openssl) | 9.6p1 | {red}no | {green}default (sntrup761x25519-sha512) |
| Ubuntu 22.04 LTS (jammy) | [3.0.2](https://packages.ubuntu.com/jammy/openssl) | 8.9p1 | {red}no | {orange}available, not default (sntrup761) |

## Proofs

```proof
curl-ubuntu-jammy
```

```proof
curl-ubuntu-noble
```
