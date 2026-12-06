---
title: Let's Encrypt
icon: letsencrypt
description: Let's Encrypt root and intermediate key algorithms and its plan to issue Merkle Tree Certificates.
vendor: Internet Security Research Group
website: https://letsencrypt.org/
alternate_urls: /letsencrypt, /le, /acme
---

[Let's Encrypt](https://letsencrypt.org/) is a free certificate authority that issues TLS certificates to websites through the ACME protocol.

All of its root and intermediate keys are classical, [RSA](/rsa/) or ECDSA P-384, as listed on its [Chains of Trust](https://letsencrypt.org/certificates/) page. Merkle Tree Certificates using [ML-DSA](/ml-dsa/) are planned; ML-DSA X.509 certificates are not announced, though Let's Encrypt is "tracking" ML-DSA in [X.509 and TLS](https://letsencrypt.org/2026/12/03/crypto-algorithms.html).

{: .target }
> [2026-12-03](https://letsencrypt.org/2026/12/03/crypto-algorithms.html): Let's Encrypt is "aiming to make MTCs generally available in early February 2027", with no committed timeline.

## What to know

- **For your server:** "If you operate servers, please ensure they support hybrid post-quantum key exchange (X25519MLKEM768)." ([2026-06-03 post](https://letsencrypt.org/2026/06/03/pq-certs.html); see [X25519MLKEM768](/x25519mlkem768/).)
- **Your ACME client needs** "support for profiles, ensure ML-DSA is a supported algorithm, and add support for acquiring landmark relative certificates." Of ten standalone clients checked, all support profiles and none support Merkle Tree Certificates.
- **ML-DSA keys in clients:** only [lego](https://go-acme.github.io/lego/) has them in a release, [`MLDSA44`, `MLDSA65`, `MLDSA87`](https://github.com/go-acme/lego/blob/v5.9.0/certcrypto/keytypes_go127.go) from v5.7.0, only when built with Go 1.27. [cert-manager](https://cert-manager.io/) merged them to master in [#9469](https://github.com/cert-manager/cert-manager/pull/9469) behind an alpha feature gate. For [Certbot](https://certbot.eff.org/) the request is [#10706](https://github.com/certbot/certbot/issues/10706), still open.

## Proofs

```proof
letsencrypt-acme-https
```
