---
title: ML-KEM
description: Post-quantum key encapsulation mechanism standardised in FIPS 203.
alternate_urls: /mlkem, /kyber, /fips203, /fips-203, /ml-kem-768, /ml-kem-1024, /mlkem768, /mlkem1024
---

ML-KEM (previously CRYSTALS-Kyber) is a key encapsulation mechanism used for key agreement, specified by NIST in [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), published 2024-08-13. It has three parameter sets: ML-KEM-512, ML-KEM-768 and ML-KEM-1024. It does not sign or authenticate; for that see [ML-DSA](/ml-dsa/).

ML-KEM is post-quantum. In deployed protocols it mostly appears in a hybrid with a classical elliptic curve exchange, such as [X25519MLKEM768](/x25519mlkem768/) in TLS 1.3 and [mlkem768x25519-sha256](/mlkem768x25519-sha256/) in SSH. [CNSA 2.0](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) lists ML-KEM-1024 for key establishment "for all classification levels".

## What to know

- **Kyber isn't ML-KEM.** Pre-standard "Kyber" code points are not compatible with ML-KEM and are marked obsolete in [the TLS registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8).
- **Hybrids:** in TLS 1.3 [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/); in SSH [mlkem768x25519-sha256](/mlkem768x25519-sha256/).
- **Pure ML-KEM isn't recommended yet.** The TLS registry lists the three pure groups with Recommended set to `N`, and [the pure SSH names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-16) are registered against an individual Internet-Draft with status MAY.

## Identifiers

Pure ML-KEM, without a classical component:

| Protocol | Identifier | Reference |
|---|---|---|
| TLS 1.3 supported group | `MLKEM512` (512, `0x0200`), `MLKEM768` (513, `0x0201`), `MLKEM1024` (514, `0x0202`) | [IANA TLS Supported Groups registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8), [draft-ietf-tls-mlkem-10](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/10/) |
| IKEv2 key exchange method | `ml-kem-512` (35), `ml-kem-768` (36), `ml-kem-1024` (37) | [IKEv2 Transform Type 4 - Key Exchange Method Transform IDs](https://www.iana.org/assignments/ikev2-parameters/ikev2-parameters.xhtml#ikev2-parameters-8) |
| SSH key exchange | `mlkem512-sha256`, `mlkem768-sha256`, `mlkem1024-sha384` | [IANA SSH Key Exchange Method Names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-16) |
