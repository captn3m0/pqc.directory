---
title: Kerberos
description: Where post-quantum algorithms fit into Kerberos, the network authentication protocol behind Active Directory.
alternate_urls: /krb5, /pkinit
---

Kerberos is the network authentication protocol behind Active Directory. It is mostly symmetric; public-key cryptography appears only in [PKINIT](https://www.rfc-editor.org/rfc/rfc4556.html) (RFC 4556), certificate login with a Diffie-Hellman or RSA reply key, and in SPAKE pre-authentication ([RFC 9588](https://datatracker.ietf.org/doc/rfc9588/)), which uses an elliptic-curve group.

No post-quantum Kerberos standard exists. The working group draft [draft-ietf-kitten-pkinit-pqc](https://datatracker.ietf.org/doc/draft-ietf-kitten-pkinit-pqc/) (00, 2026-11-30) adds [ML-KEM](/ml-kem/) key establishment to PKINIT. Neither MIT krb5 nor Heimdal has a published issue or pull request for it, and Microsoft has not said when Windows will get it.

## What to know

- **Windows:** Microsoft's [post-quantum Windows post](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370) says the roadmap extends to "authentication scenarios including TLS and Kerberos" and gives no detail.
- **Certificates come first on Active Directory:** [ML-DSA](/ml-dsa/) certificates from AD CS on Windows Server 2025 were generally available as of 2026-05, and ML-KEM is planned later. See [Microsoft](/microsoft/).
- **Old PKINIT crypto is going:** [draft-ietf-kitten-pkinit-crypto-deprec](https://datatracker.ietf.org/doc/draft-ietf-kitten-pkinit-crypto-deprec/) deprecates RSA key transport, 1024-bit Diffie-Hellman and SHA-1 in PKINIT.
