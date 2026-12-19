---
title: JOSE and JWT
icon: jsonwebtokens
description: Where post-quantum signatures fit into JSON Web Tokens and related formats.
alternate_urls: /jwt, /jws, /jwe
---

JOSE is the family of formats behind JSON Web Tokens (JWTs), and COSE is its binary counterpart. A token names its signature algorithm in the `alg` header; the names are kept in [IANA registries](https://www.iana.org/assignments/jose/jose.xhtml).

Of the post-quantum pieces, only [ML-DSA](/ml-dsa/) signatures are an RFC, [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html) (2026-05). [SLH-DSA](/slh-dsa/) signatures are [with the IESG](https://datatracker.ietf.org/doc/draft-ietf-cose-sphincs-plus/), telechat 2026-12-17, and encryption, hybrid signatures and FN-DSA are working-group drafts. The registered classical algorithms remain the common ones.

## What to know

- **Size is the obstacle.** ML-DSA-44's 2420-byte signature becomes 3227 characters in a JWT. [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265.html#section-6.1) says browsers should allow "at least 4096 bytes per cookie", so ML-DSA-44 fits only with a small payload and the larger signatures don't fit. nginx caps the whole `Cookie` header at [8k by default](https://nginx.org/en/docs/http/ngx_http_core_module.html#large_client_header_buffers).
- **Keys grow too:** a JWKS entry holds 1312 bytes for ML-DSA-44, 1952 for -65 and 2592 for -87, and every verifier fetches it.
- **Every verifier has to opt in.** [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html) says libraries must let the caller specify the supported set, so the issuer must sign with the new algorithm, publish the key, and every verifier must accept it.

## Token size

| Algorithm | Signature bytes | In a JWT (characters) | Fits in a 4096-byte cookie |
|---|---|---|---|
| `ES256` | 64 | 86 | {green}yes |
| `RS256`, 2048-bit key | 256 | 342 | {green}yes |
| ML-DSA-44 | 2420 | 3227 | {orange}only with a small payload; 869 bytes left |
| ML-DSA-65 | 3309 | 4412 | {red}no |
| ML-DSA-87 | 4627 | 6170 | {red}no |

Sizes are from [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf).
