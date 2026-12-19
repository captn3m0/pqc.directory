---
title: Debian
icon: debian
description: Which OpenSSL, OpenSSH, GnuTLS and NSS versions each Debian release ships, and what that means for hybrid key agreement.
vendor: Debian
website: https://www.debian.org/
---

[Debian](https://www.debian.org/) is a community-maintained Linux distribution, and the base for many others, including Ubuntu.

Debian 13 (trixie) is the first release with hybrid key exchange by default for both TLS and SSH: [OpenSSL 3.5.10](https://tracker.debian.org/pkg/openssl) defaults to [X25519MLKEM768](/x25519mlkem768/) and [OpenSSH 10.0p1](https://tracker.debian.org/pkg/openssh) to [mlkem768x25519-sha256](/mlkem768x25519-sha256/). Debian 12 (bookworm) has it for SSH only, with [sntrup761x25519-sha512](/sntrup761x25519-sha512/), and Debian 11 and earlier have neither.

## What to know

- **Backports:** OpenSSH 10.6p2, which enables [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/), is in trixie-backports. bookworm-backports carries OpenSSH 10.0p1, which makes `mlkem768x25519-sha256` the default there. There's no OpenSSL backport, so TLS on bookworm stays classical.
- **No system-wide policy.** Each package reads its own configuration: `Groups` for [OpenSSL](/openssl/), `KexAlgorithms` for [OpenSSH](/openssh/).

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Debian 14 (forky, testing) | [3.6.5](https://tracker.debian.org/pkg/openssl) | [10.6p2](https://tracker.debian.org/pkg/openssh) | {green}default | {green}default (mlkem768x25519-sha256) |
| Debian 13 (trixie) | [3.5.10](https://tracker.debian.org/pkg/openssl) | [10.0p1](https://tracker.debian.org/pkg/openssh) | {green}default | {green}default (mlkem768x25519-sha256) |
| Debian 12 (bookworm) | [3.0.22](https://tracker.debian.org/pkg/openssl) | [9.2p1](https://tracker.debian.org/pkg/openssh) | {red}no | {green}default (sntrup761x25519-sha512) |
| Debian 11 (bullseye) | [1.1.1w](https://packages.debian.org/bullseye/openssl) | [8.4p1](https://packages.debian.org/bullseye/openssh-server) | {red}no | {red}no |

## Proofs

```proof
curl-debian-bookworm
```

```proof
curl-debian-trixie
```
