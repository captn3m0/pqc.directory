---
title: SecP256r1MLKEM768
description: Hybrid key agreement for TLS 1.3 combining P-256 ECDH and ML-KEM-768.
alternate_urls: /p256mlkem768, /secp256r1-mlkem768
---

SecP256r1MLKEM768 is a key agreement group for [TLS 1.3](/tls-1.3/) that combines ECDH on P-256 (see [ECDSA P-256](/ecdsa-p256/)) with [ML-KEM-768](/ml-kem/). It is defined in [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) (August 2026, Standards Track).

It is hybrid. [Its TLS code point](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8) is 4587 (`0x11EB`), listed with Recommended set to `N`. Products with a FIPS mode sometimes offer it where others offer [X25519MLKEM768](/x25519mlkem768/).

## What to know

- **Why FIPS products pick it:** the elliptic curve part comes first, and RFC 10024 says "for SecP256r1MLKEM768 and SecP384r1MLKEM1024, the ECDHE implementation must be certified, whereas the ML-KEM implementation does not require certification".
- **Size:** the client share is 1249 bytes and the server share 1153 bytes.
- **Old draft group:** `SecP256r1Kyber768Draft00` (25498) is marked obsolete in [the registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8).

## Identifiers

| Protocol | Identifier | Reference |
|---|---|---|
| TLS 1.3 supported group | `SecP256r1MLKEM768`, 4587 (`0x11EB`) | [IANA TLS Supported Groups registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8) |
| SSH key exchange (separate construction) | `mlkem768nistp256-sha256` ([RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html)) | [IANA SSH Key Exchange Method Names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-16) |
