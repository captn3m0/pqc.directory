---
title: OCSP
description: Where post-quantum signatures fit into the Online Certificate Status Protocol, and why OCSP is being phased out on the public web.
alternate_urls: /ocsp-stapling
---

The Online Certificate Status Protocol ([OCSP](https://www.rfc-editor.org/rfc/rfc6960.html)) lets a client ask whether a certificate has been revoked, and gets a reply signed by the CA or a responder it has delegated to.

OCSP responses are signed with classical algorithms such as [RSA](/rsa/) or [ECDSA](/ecdsa-p256/), and there's no OCSP-specific post-quantum document. The [Merkle Tree Certificates draft](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/) lets a CA's cosigner key sign OCSP responses directly. OCSP itself is on its way out on the public web.

## What to know

- **CAs are dropping it.** CA/Browser Forum ballot [SC-063](https://cabforum.org/2023/07/14/ballot-sc063v4-make-ocsp-optional-require-crls-and-incentivize-automation/) made OCSP optional and required [CRLs](/crl/). [Let's Encrypt](/lets-encrypt/) switched off its OCSP responders on [2025-08-06](https://letsencrypt.org/2024/12/05/ending-ocsp).
- **Browsers don't ask.** Chrome [does not generally make online OCSP or CRL checks](https://www.chromium.org/Home/chromium-security/crlsets/), and Firefox replaced OCSP with CRLite [in version 137](https://hacks.mozilla.org/2025/08/crlite-fast-private-and-comprehensive-certificate-revocation-checking-in-firefox/).
- **Size:** an ML-DSA-44 signature is 2,420 bytes, and a stapled response adds it to every [TLS](/tls-1.3/) handshake.
