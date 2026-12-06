---
title: PHP
icon: php
description: The PHP runtime, which takes its TLS and public-key cryptography from OpenSSL, libcurl and libsodium.
vendor: The PHP Group
website: https://www.php.net/
purl: pkg:generic/php
---

[PHP](https://www.php.net/) is a server-side scripting language. Its runtime takes TLS and public-key cryptography from OpenSSL, libcurl and libsodium.

PHP doesn't set a group list, so a build against [OpenSSL](/openssl/) 3.5 or later offers the hybrid group [X25519MLKEM768](/x25519mlkem768/) in [TLS 1.3](/tls-1.3/) by default. With an earlier OpenSSL it's classical. The `sodium` extension has ML-KEM-768 and the X-Wing hybrid KEM from PHP 8.6 with libsodium [1.0.22 or later](https://github.com/php/php-src/blob/474d5e0805abd78d145cddea8cec6393856177d6/UPGRADING#L868-L879).

{: .guidance }
> For `curl` extension requests, call `curl_setopt($ch, CURLOPT_SSL_EC_CURVES, 'X25519MLKEM768:X25519');` to [set groups explicitly](https://github.com/php/php-src/blob/94519df8b69ad4c886789b983254695675de22c0/ext/curl/curl.stub.php#L3397-L3405).

## What to know

- **Check your OpenSSL** with `php -r 'echo OPENSSL_VERSION_TEXT, PHP_EOL;'`.
- **Streams can't drop classical groups.** They have no option for choosing TLS groups. A [pull request to add one](https://github.com/php/php-src/pull/26064) is open.
- **No post-quantum keys in `openssl`.** The extension only defines key types for classical algorithms, and a request for [ML-KEM](/ml-kem/) and [ML-DSA](/ml-dsa/) support [is open](https://github.com/php/php-src/issues/22862).
- **Docker images differ by base.** Official images compile PHP against the base image's OpenSSL, so `trixie` and `bookworm` variants differ.

## Which version you have

| Distribution | PHP | OpenSSL | Hybrid by default |
|---|---|---|---|
| Debian 12 (bookworm) | [8.2](https://packages.debian.org/bookworm/php-cli) | 3.0.22 | {red}no |
| Debian 13 (trixie) | [8.4](https://packages.debian.org/trixie/php-cli) | 3.5.10 | {green}yes |
| Ubuntu 24.04 (noble) | [8.3](https://packages.ubuntu.com/noble/php-cli) | 3.0.13 | {red}no |
| Ubuntu 26.04 (resolute) | [8.5](https://packages.ubuntu.com/resolute/php-cli) | 3.5.5 | {green}yes |
| Alpine 3.25 | [8.4.28 (`php84`), 8.5.13 (`php85`)](https://pkgs.alpinelinux.org/packages?name=php8*&branch=v3.25&arch=x86_64) | 3.5.10 | {green}yes |
| Docker `php:8.4-cli` | [8.4.28](https://github.com/docker-library/php/tree/8f7cce49542f60a52d87a852a46a734cc1de78fc/8.4) | from `debian:trixie-slim` | {green}yes |
| Docker `php:8.4-cli-bookworm` | 8.4.28 | from `debian:bookworm-slim` | {red}no |

## Proofs

```proof
php-8.4-cli
php-8.4-alpine
php-8.3-cli
```
