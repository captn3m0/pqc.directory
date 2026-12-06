---
title: ML-DSA
description: Post-quantum digital signature algorithm standardised in FIPS 204.
alternate_urls: /mldsa, /dilithium, /fips204, /fips-204, /ml-dsa-44, /ml-dsa-65, /ml-dsa-87
---

ML-DSA (previously CRYSTALS-Dilithium) is a digital signature algorithm specified by NIST in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), published 2024-08-13. It has [three parameter sets](https://www.rfc-editor.org/rfc/rfc9881.html): ML-DSA-44, ML-DSA-65 and ML-DSA-87. It signs and verifies, and does not establish keys; for that see [ML-KEM](/ml-kem/).

ML-DSA is post-quantum. [CNSA 2.0](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) lists ML-DSA-87 for digital signatures "for all classification levels". Identifiers exist for X.509, TLS 1.3, JOSE and COSE, SSH and DNSSEC, and several of them are still defined by Internet-Drafts.

## What to know

- **Sizes:** ML-DSA-44 has a 1312-byte public key and a 2420-byte signature; ML-DSA-65 has 1952 and 3309 bytes ([RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html)).
- **Not on the public web yet.** Chrome does not plan to add X.509 certificates containing post-quantum algorithms to its public root store; see [Merkle Tree Certificates](/merkle-tree-certificates/). The Chrome Root Program [testing page](https://googlechrome.github.io/chromerootprogram/cqrp/testing/) says Chrome 150 supports ML-DSA in private PKI hierarchies.
- **TLS and DNSSEC code points aren't final.** [The TLS registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme) lists the three signature schemes with Recommended set to `N`, and [the DNSSEC registry](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml) lists algorithm 18 against an Internet-Draft, with MAY for signing and validation.
- **Hybrids have their own names:** in SSH see [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/).

## Identifiers

| Protocol | Identifier | Reference |
|---|---|---|
| X.509 OID | `id-ml-dsa-44` `2.16.840.1.101.3.4.3.17`, `id-ml-dsa-65` `2.16.840.1.101.3.4.3.18`, `id-ml-dsa-87` `2.16.840.1.101.3.4.3.19` | [RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) |
| TLS 1.3 signature scheme ([draft-ietf-tls-mldsa-06](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/)) | `mldsa44` (`0x0904`), `mldsa65` (`0x0905`), `mldsa87` (`0x0906`) | [IANA TLS SignatureScheme registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme) |
| JOSE `alg` ([RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html)) | `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87` | [JSON Web Signature and Encryption Algorithms](https://www.iana.org/assignments/jose/jose.xhtml#web-signature-encryption-algorithms) |
| COSE algorithm | `ML-DSA-44` (-48), `ML-DSA-65` (-49), `ML-DSA-87` (-50) | [IANA COSE Algorithms](https://www.iana.org/assignments/cose/cose.xhtml#algorithms) |
| SSH public key algorithm | `ssh-mldsa-44`, `ssh-mldsa-65`, `ssh-mldsa-87` | [IANA SSH Public Key Algorithm Names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) |
| DNSSEC algorithm number ([draft-westerbaan-dnssec-mldsa-03](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/)) | 18, `MLDSA44` (ML-DSA-44 only) | [IANA DNS Security Algorithm Numbers](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml) |
