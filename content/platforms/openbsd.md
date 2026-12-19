---
title: OpenBSD
icon: openbsd
description: Which LibreSSL and OpenSSH versions each OpenBSD release ships, from OpenBSD's release announcements.
vendor: OpenBSD
website: https://www.openbsd.org/
---

[OpenBSD](https://www.openbsd.org/) is a BSD operating system. It develops OpenSSH and ships [LibreSSL](/libressl/) as its TLS library, so the OpenSSL version thresholds do not apply to it.

OpenBSD 8.0 has hybrid key exchange by default for both TLS and SSH. It ships [LibreSSL 4.4.0](https://cdn.openbsd.org/pub/OpenBSD/8.0/ANNOUNCEMENT), whose release notes say "Use X25519MLKEM768 as the preferred group for TLSv1.3 connections in libtls", and OpenSSH 10.6 with "experimental ssh(1) support for composite post-quantum mldsa44-ed25519 signature scheme". Releases 7.1 to 7.9 have it for SSH only; 7.9 supports the hybrid in TLS, but its default isn't documented.

## What to know

- **No system-wide policy.** Configure each program, for SSH with `KexAlgorithms` in `ssh_config` and `sshd_config` ([OpenSSH](/openssh/)).
- **Only the two newest releases get fixes:** "Only the two most recent OpenBSD releases receive security and reliability fixes for the base system" ([FAQ](https://www.openbsd.org/faq/faq5.html)).

## Which version you have

| Release | LibreSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| OpenBSD 8.0 | [4.4.0](https://cdn.openbsd.org/pub/OpenBSD/8.0/ANNOUNCEMENT) | [10.6](https://cdn.openbsd.org/pub/OpenBSD/8.0/ANNOUNCEMENT) | {green}default | {green}default (mlkem768x25519-sha256) |
| OpenBSD 7.9 | [4.3.0](https://cdn.openbsd.org/pub/OpenBSD/7.9/ANNOUNCEMENT) | [10.3](https://cdn.openbsd.org/pub/OpenBSD/7.9/ANNOUNCEMENT) | {grey}not stated | {green}default (mlkem768x25519-sha256) |
| OpenBSD 7.8 (end of life) | [4.2.0](https://cdn.openbsd.org/pub/OpenBSD/7.8/ANNOUNCEMENT) | [10.2](https://cdn.openbsd.org/pub/OpenBSD/7.8/ANNOUNCEMENT) | {red}no | {green}default (mlkem768x25519-sha256) |
