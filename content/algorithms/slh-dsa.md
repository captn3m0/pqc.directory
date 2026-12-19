---
title: SLH-DSA
description: Stateless hash-based post-quantum signature algorithm standardised in FIPS 205.
alternate_urls: /slhdsa, /sphincs, /sphincsplus, /fips205, /fips-205
---

SLH-DSA is a hash-based digital signature algorithm, specified by NIST in [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final), published 2024-08-13, and "based on SPHINCS+".

It is post-quantum and is used as a pure algorithm, with no classical half. X.509 identifiers are defined for twelve parameter sets in [RFC 9909](https://www.rfc-editor.org/rfc/rfc9909.html). It is not part of [CNSA 2.0](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), which lists [ML-DSA](/ml-dsa/) for general signatures, and the stateful schemes LMS and XMSS for signing firmware and software.

## What to know

- **Parameter sets:** [the twelve](https://www.rfc-editor.org/rfc/rfc9909.html) are SHA-2 and SHAKE variants at three sizes (128, 192, 256), each in a small-signature (`s`) and a fast (`f`) form.
- **TLS code points aren't final:** [they are registered](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme) against the individual Internet-Draft `draft-reddy-tls-slhdsa-01`, with Recommended set to `N`.

## Identifiers

| Protocol | Identifier | Reference |
|---|---|---|
| X.509 OID | `id-slh-dsa-sha2-128s` through `id-slh-dsa-shake-256f`, `2.16.840.1.101.3.4.3.20` to `2.16.840.1.101.3.4.3.31` | [RFC 9909](https://www.rfc-editor.org/rfc/rfc9909.html) |
| TLS 1.3 signature scheme | `slhdsa_sha2_128s` (`0x0911`) through `slhdsa_shake_256f` (`0x091C`) | [IANA TLS SignatureScheme registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme) |
