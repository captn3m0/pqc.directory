---
title: curl
icon: curl
description: Command-line tool and library (libcurl) for transferring data over HTTPS and many other protocols.
vendor: curl project
website: https://curl.se/
purl: pkg:generic/curl
---

[curl](https://curl.se/) is a command-line tool and library (libcurl) for transferring data over HTTPS and many other protocols.

curl doesn't implement TLS itself, so key agreement in [TLS 1.3](/tls-1.3/) is whatever its TLS library does. Built against [OpenSSL](/openssl/) 3.5 or later, curl offers the hybrid group [X25519MLKEM768](/x25519mlkem768/) by default. With an earlier OpenSSL it's classical. curl has no post-quantum setting for server certificates.

{: .guidance }
> To require the hybrid group on an OpenSSL 3.5 or later build, run `curl --curves X25519MLKEM768 https://example.com/`.

## What to know

- **Check the TLS library** with `curl --version`; it's on the first line, for example `OpenSSL/3.5.10`. Builds can also use [GnuTLS](/gnutls/), [rustls](/rustls/), [wolfSSL](/wolfssl/), [Schannel](/microsoft/windows/) and [others](https://github.com/curl/curl/blob/master/docs/INSTALL.md#select-tls-backend).
- **`--curves` replaces the library's default list**, so include the hybrid if you set it: `curl --curves X25519MLKEM768:X25519 https://example.com/`. In libcurl it's [`CURLOPT_SSL_EC_CURVES`](https://github.com/curl/curl/blob/7799f720cb9bd3ce1c1e41d18967816e07238e87/docs/libcurl/opts/CURLOPT_SSL_EC_CURVES.md), on OpenSSL and wolfSSL builds, from 7.73.0.
- **System-wide:** set the group list in OpenSSL's configuration instead, and it applies to every OpenSSL program.

## Which version you have

| Distribution | curl | OpenSSL in the distribution |
|---|---|---|
| Debian 12 (bookworm) | [7.88.1](https://packages.debian.org/bookworm/curl) | 3.0.22 |
| Debian 13 (trixie) | [8.14.1](https://packages.debian.org/trixie/curl) | 3.5.10 |
| Ubuntu 24.04 (noble) | [8.5.0](https://packages.ubuntu.com/noble/curl) | 3.0.13 |
| Ubuntu 26.04 (resolute) | [8.18.0](https://packages.ubuntu.com/resolute/curl) | 3.5.5 |
| Alpine 3.25 | [8.23.0](https://pkgs.alpinelinux.org/packages?name=curl&branch=v3.25&arch=x86_64) | 3.5.10 |

## Proofs

```proof
curl-latest
```
