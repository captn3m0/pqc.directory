---
title: Certificate revocation lists
description: Where post-quantum signatures fit into X.509 certificate revocation lists, and how browsers avoid fetching them.
alternate_urls: /crls
---

A certificate revocation list (CRL), defined in [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280.html), is a list of revoked certificate serial numbers, signed by the CA or a CRL issuer it has delegated to.

CRLs can already be signed with [ML-DSA](/ml-dsa/) ([RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html)) or [SLH-DSA](/slh-dsa/) ([RFC 9909](https://www.rfc-editor.org/rfc/rfc9909.html)); the [X.509](/x509/) page lists which software supports them. Public CAs aren't affected yet, because Chrome has [no immediate plan](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) to add post-quantum X.509 certificates to its root store.

## What to know

- **Size:** RFC 9909 warns that "Large CRLs might also exceed the size limits of HSM signing operations when using Pure SLH-DSA."
- **Browsers rarely fetch CRLs.** Chrome [does not generally fetch CRLs](https://www.chromium.org/Home/chromium-security/crlsets/) and ships CRLSets instead. Firefox has used [CRLite](https://hacks.mozilla.org/2025/08/crlite-fast-private-and-comprehensive-certificate-revocation-checking-in-firefox/) by default on desktop since version 137.
- **Short-lived certificates skip revocation.** Let's Encrypt's [six-day certificates](https://letsencrypt.org/2025/01/16/6-day-and-ip-certs), generally available since 2026-01-15, carry no OCSP or CRL URLs.
- **Coming next:** the [Merkle Tree Certificates draft](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/) lets a CA's cosigner key sign a CRL directly.
