---
title: TLS 1.3
description: Where post-quantum algorithms fit into TLS 1.3 key agreement and authentication.
alternate_urls: /tls, /tls13, /tls1.3, /https
---

Transport Layer Security (TLS) 1.3 is the protocol that encrypts most web traffic. It is specified in [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html) (July 2026), which obsoletes RFC 8446.

Key agreement has a standard. [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) defines three hybrid key agreement groups, for TLS 1.3 only, and [X25519MLKEM768](/x25519mlkem768/) is the one marked Recommended. Authentication doesn't yet: [ML-DSA](/ml-dsa/) signature schemes have [code points](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-signaturescheme), but they're defined by an [Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/). The two are negotiated separately, so a connection can use a hybrid for key agreement and a classical algorithm for authentication. For public web certificates, see [Web PKI](/web-pki/).

## What to know

- **Downgrade is covered:** "For all handshake modes, the Finished MAC (and, where present, the signature) prevents downgrade attacks." Two peers that both support a hybrid group can't be made to fall back to a classical one.
- **There's no "post-quantum required" message.** An endpoint enforces it by offering or accepting only the groups it wants and failing otherwise.
- **A post-quantum certificate isn't enough while clients trust classical CAs:** "an attacker can always target the client's [weakest supported authentication option](https://www.chromium.org/Home/chromium-security/post-quantum-auth-roadmap/)".
- **CNSA 2.0:** the [TLS profile draft](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) permits only `MLKEM1024` and `mldsa87`.

## Code points

| Name | Code point | Kind | Status |
|---|---|---|---|
| [X25519MLKEM768](/x25519mlkem768/) | 4588 | hybrid group | {green}RFC 10024; Recommended `Y` |
| [SecP256r1MLKEM768](/secp256r1mlkem768/) | 4587 | hybrid group | {green}RFC 10024; Recommended `N` |
| [SecP384r1MLKEM1024](/secp384r1mlkem1024/) | 4589 | hybrid group | {green}RFC 10024; Recommended `N` |
| `MLKEM512`, `MLKEM768`, `MLKEM1024` | 512, 513, 514 | pure group | [draft-ietf-tls-mlkem-10](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/10/); Recommended `N` |
| `mldsa44`, `mldsa65`, `mldsa87` | `0x0904`, `0x0905`, `0x0906` | signature scheme | [draft-ietf-tls-mldsa-06](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/); Recommended `N` |
