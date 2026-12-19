---
title: Alpine Linux
icon: alpinelinux
description: Which OpenSSL, OpenSSH, GnuTLS and NSS versions each Alpine release ships, and what that means for hybrid key agreement.
vendor: Alpine Linux
website: https://alpinelinux.org/
---

[Alpine Linux](https://alpinelinux.org/) is a Linux distribution built around a small base system, and is widely used as the base of container images.

Every supported release, 3.22 to 3.25, has hybrid key exchange by default for both TLS and SSH: [OpenSSL 3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.25&arch=x86_64) defaults to [X25519MLKEM768](/x25519mlkem768/), and OpenSSH defaults to [mlkem768x25519-sha256](/mlkem768x25519-sha256/). Alpine 3.25 also enables the hybrid signature key [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/). Alpine 3.16 to 3.21 have it for SSH only, and 3.15 has neither by default.

## What to know

- **No system-wide switch.** Configure each library: `Groups` for [OpenSSL](/openssl/), `KexAlgorithms` for [OpenSSH](/openssh/).
- **Alpine 3.21** shipped OpenSSL 3.3.7, which is classical for TLS, and reached [end of support](https://alpinelinux.org/releases/) on 2026-11-01. Upgrade the base image.

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Alpine 3.25 | [3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.25&arch=x86_64) | [10.6_p2](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.25&arch=x86_64) | {green}default | {green}default (mlkem768x25519-sha256) |
| Alpine 3.24 | [3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.24&arch=x86_64) | [10.3_p1](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.24&arch=x86_64) | {green}default | {green}default (mlkem768x25519-sha256) |
| Alpine 3.23 | [3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.23&arch=x86_64) | [10.2_p1](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.23&arch=x86_64) | {green}default | {green}default (mlkem768x25519-sha256) |
| Alpine 3.22 | [3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.22&arch=x86_64) | [10.0_p1](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.22&arch=x86_64) | {green}default | {green}default (mlkem768x25519-sha256) |
| Alpine 3.21 (end of life) | [3.3.7](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.21&arch=x86_64) | [9.9_p2](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.21&arch=x86_64) | {red}no | {green}default (sntrup761x25519-sha512) |
