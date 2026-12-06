---
title: Merkle Tree Certificates
description: A certificate format that integrates transparency logging, planned by browsers as the route to post-quantum authentication on the web.
alternate_urls: /mtc, /mtcs, /merkle-tree-certs
---

Merkle Tree Certificates (MTCs) are a certificate format that builds transparency logging into the certificate itself. They are defined by [draft-ietf-plants-merkle-tree-certs-09](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/) (2026-12-02), which is not yet an RFC.

An MTC is a certificate format, not a signature algorithm, and browser vendors name it as the way post-quantum authentication will reach the public web. [Chrome has said](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) it will not add traditional X.509 certificates containing post-quantum algorithms to its public root store, and will rely on MTCs instead. [Chrome's test programme](https://googlechrome.github.io/chromerootprogram/cqrp/testing/) accepts only [ML-DSA-44](/ml-dsa/) cosigner keys (OID `2.16.840.1.101.3.4.3.17`). See [Web PKI](/web-pki/) for context.

## What to know

- **Why:** size. The draft says "ML-DSA-44 uses 1,312 bytes per public key and 2,420 bytes per signature", and today's design with "two SCTs and a leaf certificate signature add 7,260 bytes of authentication overhead with ML-DSA-44".
- **Two forms:** standalone certificates carry the CA signature and cosignatures; landmark-relative certificates are "an optional size optimization that avoids the need for any signatures, assuming an up-to-date client that has some predistributed log information".
- **The server's own key is a separate choice:** [Chrome's testing page](https://googlechrome.github.io/chromerootprogram/cqrp/testing/) says there is no key restriction on test subscriber certificates.
- **Draft revisions don't interoperate:** Chrome's test root store requires new CA cosigners to follow at least revision -07, still supports -05 "for some time", and "will not support -06".
