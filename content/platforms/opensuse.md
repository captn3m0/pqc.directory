---
title: openSUSE
icon: opensuse
description: Which OpenSSL, OpenSSH, GnuTLS and NSS versions openSUSE Tumbleweed and Leap ship, and what that means for hybrid key agreement.
vendor: openSUSE Project
website: https://www.opensuse.org/
alternate_urls: /suse, /leap, /tumbleweed
---

[openSUSE](https://www.opensuse.org/) is a community Linux distribution with a rolling release, Tumbleweed, and the Leap releases, which are versioned.

Tumbleweed and Leap 16.0 and later have hybrid key exchange by default for both TLS and SSH. They ship OpenSSL 3.5, so [X25519MLKEM768](/x25519mlkem768/) is the default for TLS 1.3, and OpenSSH 10.0p2 or later, which defaults to `mlkem768x25519-sha256`. Tumbleweed's OpenSSH 10.6p2 also enables `ssh-mldsa44-ed25519`. [Leap 15.6](https://download.opensuse.org/distribution/leap/15.6/repo/oss/x86_64/) has it for SSH only, and Leap 15.5 and earlier have neither.

## What to know

- **No system-wide policy.** [Configuration is per library](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/16.0/release-notes-leap-160.txt): `Groups` for [OpenSSL](/openssl/), `KexAlgorithms` for [OpenSSH](/openssh/).
- **Leap 15.6** ships OpenSSL 3.1.4, which is classical for TLS, and reached end of life on 2026-04-30. Move to Leap 16.

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Tumbleweed | [3.5.3](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/) | 10.6p2 | {green}default | {green}default (mlkem768x25519-sha256) |
| Leap 16.1 | [3.5.0](https://download.opensuse.org/distribution/leap/16.1/repo/oss/x86_64/) | 10.3p1 | {green}default | {green}default (mlkem768x25519-sha256) |
| Leap 16.0 | [3.5.0](https://download.opensuse.org/distribution/leap/16.0/repo/oss/x86_64/) | 10.0p2 | {green}default | {green}default (mlkem768x25519-sha256) |
| Leap 15.6 (end of life) | [3.1.4](https://download.opensuse.org/distribution/leap/15.6/repo/oss/x86_64/) | 9.6p1 | {red}no | {green}default (sntrup761x25519-sha512) |
