---
title: Certificate Transparency
description: Where post-quantum signatures fit into Certificate Transparency logs and SCTs, and what Chrome's log policy says about them.
alternate_urls: /ct, /sct
---

Certificate Transparency (CT) is a set of public, append-only logs of issued certificates, so that mis-issuance can be found. It's part of the [Web PKI](/web-pki/).

There is no post-quantum log signature. A log answers each submitted certificate with a Signed Certificate Timestamp (SCT), signed with the log's key, and [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962.html) has logs sign with ECDSA P-256 or RSA. Chrome's [log policy](https://googlechrome.github.io/CertificateTransparency/log_policy.html) keeps post-quantum chains out: logs must not accept roots with post-quantum or composite keys such as [ML-DSA](/ml-dsa/) or [SLH-DSA](/slh-dsa/), and from 2026-12-15 they must reject submissions whose chain uses them. The planned route is [Merkle Tree Certificates](/merkle-tree-certificates/).

## What to know

- **Size:** with ML-DSA-44, two SCTs and a leaf signature [come to 7,260 bytes](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/). Merkle Tree Certificates avoid this by building logging into issuance.
- **New logs:** Chrome requires new log applicants to follow [static-ct-api v1.1.0](https://googlechrome.github.io/CertificateTransparency/log_policy.html), and accepts RFC 6962 logs only from applicants before 2027-01-01. [Let's Encrypt](/lets-encrypt/) is [retiring its RFC 6962 logs](https://letsencrypt.org/2025/08/14/rfc-6962-logs-eol) for static ones.
- **Log operators and MTC:** Phase 2 of Chrome's [plan](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) invites CT log operators to help bootstrap public Merkle Tree Certificates.
