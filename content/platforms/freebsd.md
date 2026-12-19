---
title: FreeBSD
icon: freebsd
description: Which OpenSSL and OpenSSH versions the FreeBSD base system ships in each supported release.
vendor: The FreeBSD Project
website: https://www.freebsd.org/
---

[FreeBSD](https://www.freebsd.org/) is a BSD operating system that ships OpenSSL and OpenSSH in its base system, so their versions follow the release rather than a package repository.

FreeBSD 15.1 is the supported release with hybrid key exchange by default for both TLS and SSH: it ships [OpenSSL 3.5.9](https://github.com/freebsd/freebsd-src/tree/3eb35a58c777061124012cd868fda7e47771c022/crypto), so [X25519MLKEM768](/x25519mlkem768/) is the default for TLS 1.3. [Releases 14.5 and 14.4](https://github.com/freebsd/freebsd-src/tree/6883ae722e14b743f10db462bb09a58a26dc4743/crypto) ship OpenSSL 3.0.22 and are classical for TLS key agreement. All three ship OpenSSH 10.0p2, which defaults to [mlkem768x25519-sha256](/mlkem768x25519-sha256/) but doesn't enable `ssh-mldsa44-ed25519`.

## What to know

- **14.x is classical for TLS.** Hybrid TLS needs 15.1; 14.4 is supported only until 2026-12-31.
- **Ports are separate.** GnuTLS and NSS come from ports, not the base system.

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| FreeBSD 15.1 | [3.5.9](https://github.com/freebsd/freebsd-src/tree/3eb35a58c777061124012cd868fda7e47771c022/crypto) | [10.0p2](https://github.com/freebsd/freebsd-src/tree/3eb35a58c777061124012cd868fda7e47771c022/crypto) | {green}default | {green}default (mlkem768x25519-sha256) |
| FreeBSD 14.5 | [3.0.22](https://github.com/freebsd/freebsd-src/tree/6883ae722e14b743f10db462bb09a58a26dc4743/crypto) | [10.0p2](https://github.com/freebsd/freebsd-src/tree/6883ae722e14b743f10db462bb09a58a26dc4743/crypto) | {red}no | {green}default (mlkem768x25519-sha256) |
| FreeBSD 14.4 | [3.0.22](https://github.com/freebsd/freebsd-src/tree/e827cf55582ace2b80a5c8af8b4b1999497381bf/crypto) | [10.0p2](https://github.com/freebsd/freebsd-src/tree/e827cf55582ace2b80a5c8af8b4b1999497381bf/crypto) | {red}no | {green}default (mlkem768x25519-sha256) |
