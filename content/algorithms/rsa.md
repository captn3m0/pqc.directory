---
title: RSA
description: Classical public-key algorithm used for signatures and, in older protocols, key transport.
alternate_urls: /rsa-2048, /rsa2048
---

RSA is a public-key algorithm specified in [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html) (PKCS #1). It is used mainly for signatures on certificates, TLS handshakes, SSH keys, DNSSEC records and JSON Web Tokens, and it can also encrypt a key to a recipient, although [TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html) "does not use RSA key transport".

RSA is classical, so it is not post-quantum. Guidance about it is always about a modulus size (2048, 3072 or 4096 bits), and CNSA 1.0 sets a "Minimum 3072-bit modulus". It is not in the [CNSA 2.0](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) table.

## What to know

- **The name doesn't tell you the key size.** Identifiers give the scheme and hash; the size has to be read from the key or certificate.
- **Roots:** the [NSA advisory of December 2026](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) says "Verify the use of RSA 3K or P-384 as the base size for roots when updating infrastructure", with the footnote "2K may be required for legacy support in certain instances."
- **SSH:** [the three names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) use the same `ssh-rsa` key format; the name selects the signature hash.

## Identifiers

| Protocol | Identifier | Reference |
|---|---|---|
| TLS signature scheme | `rsa_pss_rsae_sha256` (`0x0804`), `rsa_pss_rsae_sha384` (`0x0805`), `rsa_pss_rsae_sha512` (`0x0806`); `rsa_pkcs1_sha256` (`0x0401`) and siblings | [IANA TLS SignatureScheme registry](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme) |
| SSH public key algorithm | `rsa-sha2-256`, `rsa-sha2-512`; `ssh-rsa` is the SHA-1 form | [IANA SSH Public Key Algorithm Names](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) |
| DNSSEC algorithm number | 8, `RSASHA256`; 10, `RSASHA512` | [IANA DNS Security Algorithm Numbers](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml) |
| JOSE `alg` | `RS256` (RSASSA-PKCS1-v1_5 with SHA-256), `PS256` (RSASSA-PSS) | [JSON Web Signature and Encryption Algorithms](https://www.iana.org/assignments/jose/jose.xhtml#web-signature-encryption-algorithms) |
