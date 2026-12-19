---
title: OpenSSL
icon: openssl
description: TLS and general-purpose cryptography library used by most open source servers and clients.
vendor: OpenSSL Foundation
website: https://www.openssl-library.org/
purl: pkg:generic/openssl
---

[OpenSSL](https://www.openssl-library.org/) is a TLS and general-purpose cryptography library. It sits behind [curl](/curl/), [nginx](/nginx/), [PHP](/php/), [Node.js](/nodejs/) and [Python](/python/), and their post-quantum support follows the OpenSSL version they build against.

From [3.5.0](https://github.com/openssl/openssl/blob/master/CHANGES.md#openssl-35) (2025-04-08), [X25519MLKEM768](/x25519mlkem768/) is first in the default TLS 1.3 group list, so a client sends key shares for it and X25519 without configuration. The same release added [ML-KEM](/ml-kem/), [ML-DSA](/ml-dsa/), [SLH-DSA](/slh-dsa/) and the hybrid groups [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/). Versions before 3.5 are classical unless a third-party provider is loaded.

## What to know

- **Hybrid only:** set `Groups = X25519MLKEM768:SecP256r1MLKEM768:SecP384r1MLKEM1024`. A peer that supports none of them [fails the handshake](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/).
- **Certificates:** ML-DSA is first in the default signature list, but a server needs an ML-DSA certificate and key to use it.
- **4.0:** [4.0.0](https://github.com/openssl/openssl/blob/master/CHANGES.md#openssl-40) (2026-04-14) added `SecP256r1MLKEM768` and `curveSM2MLKEM768` to the default group list.
- **Distributions can change defaults.** On [RHEL](/rhel/) and [Fedora](/fedora/), crypto-policies set the groups, not OpenSSL.

## Which version you have

Run `openssl version`. The last column follows the upstream series.

| Distribution | OpenSSL | Hybrid by default |
|---|---|---|
| [Debian 12 (bookworm)](/debian/) | [3.0.22](https://packages.debian.org/bookworm/openssl) | {red}no |
| [Debian 13 (trixie)](/debian/) | [3.5.10](https://packages.debian.org/trixie/openssl) | {green}yes |
| [Ubuntu 24.04 (noble)](/ubuntu/) | [3.0.13](https://packages.ubuntu.com/noble/openssl) | {red}no |
| [Ubuntu 26.04 (resolute)](/ubuntu/) | [3.5.5](https://packages.ubuntu.com/resolute/openssl) | {green}yes |
| [RHEL 10.3](/rhel/) | [3.5.9](https://repo.almalinux.org/almalinux/10.3/BaseOS/x86_64/os/Packages/) | {green}yes |
| [RHEL 9.9](/rhel/) | [3.5.9](https://repo.almalinux.org/almalinux/9.9/BaseOS/x86_64/os/Packages/) | {orange}with `update-crypto-policies --set DEFAULT:PQ` |
| [RHEL 8.10](/rhel/) | [1.1.1k](https://repo.almalinux.org/almalinux/8/BaseOS/x86_64/os/Packages/) | {red}no |
| [Fedora 45](/fedora/) | [4.0.3](https://bodhi.fedoraproject.org/updates/?packages=openssl&releases=F45&status=stable) | {green}yes |
| [Alpine 3.22 to 3.25](/alpine/) | [3.5.10](https://pkgs.alpinelinux.org/packages?name=openssl&branch=v3.25&arch=x86_64) | {green}yes |
| [Amazon Linux 2023](/amazon-linux/) | [3.5.8](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20261204.md) | {green}yes |
| [FreeBSD 15.1](/freebsd/) | [3.5.9](https://github.com/freebsd/freebsd-src/blob/3eb35a58c777061124012cd868fda7e47771c022/crypto/openssl/VERSION.dat) | {green}yes |
| [FreeBSD 14.5](/freebsd/) | [3.0.22](https://github.com/freebsd/freebsd-src/blob/3eb35a58c777061124012cd868fda7e47771c022/crypto/openssl/VERSION.dat) | {red}no |

OpenBSD uses [LibreSSL (4.4.0 in 8.0)](https://cdn.openbsd.org/pub/OpenBSD/8.0/ANNOUNCEMENT), see [OpenBSD](/openbsd/).
