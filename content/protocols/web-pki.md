---
title: Web PKI
description: Certificates for public websites, and how post-quantum authentication is planned to reach them.
alternate_urls: /webpki, /pki
---

The Web PKI is the system of certification authorities (CAs) and browser root stores that lets a browser authenticate a public website. It handles authentication only. Key agreement is negotiated in [TLS](/tls-1.3/).

Chrome has no publicly trusted post-quantum certificates in production use. It [won't add](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) traditional X.509 certificates containing post-quantum algorithms to its root store, and will use [Merkle Tree Certificates](/merkle-tree-certificates/) instead, an [Internet-Draft at revision -09](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/). Private PKIs are a different story: [ML-DSA in X.509](https://www.rfc-editor.org/rfc/rfc9881.html) is standardised, and Chrome supports it for private hierarchies [from Chrome 150](https://googlechrome.github.io/chromerootprogram/cqrp/testing/).

{: .target }
> 2027 Q1: [Chrome's plan](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) starts public Merkle Tree Certificates with CT log operators, and opens its MTC-only root store to more CAs in 2027 Q3.

{: .blocked }
> [A site cannot enforce post-quantum authentication](https://www.chromium.org/Home/chromium-security/post-quantum-auth-roadmap/) for itself today, because a CRQC can still compromise a trusted classical CA's key and forge a certificate for the site.

## What to know

- **ECDSA P-256 CA keys:** from 2027-03-15 [Chrome intends](https://blog.google/security/keeping-https-connections-safe-in-chrome/) to stop trusting CA keys that use [ECDSA P-256](/ecdsa-p256/), and will show a full-page warning on sites whose certificate chains to one.
- **Every signature in the chain counts:** the handshake signature, the CA and intermediate CA signatures, and the Certificate Transparency log signatures.
- **Site keys can stay classical for longer.** [The Chromium roadmap](https://www.chromium.org/Home/chromium-security/post-quantum-auth-roadmap/) has a stage that "does not trust any classical CAs" but "Still allows classical TLS keys (in certificates signed by PQ CAs)". ML-DSA for the handshake signature is in [draft-ietf-tls-mldsa-06](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/).
- **Opt-in downgrade protection is planned:** Chrome's Phase 3 "will also introduce the ability for sites to opt in to downgrade protections".
