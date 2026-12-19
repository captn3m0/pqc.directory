---
title: Cloudflare visitor connections
description: TLS and QUIC from browsers and other clients to Cloudflare, and the certificates Cloudflare serves.
vendor: Cloudflare
website: https://developers.cloudflare.com/ssl/post-quantum-cryptography/
---

Visitor connections are the TLS and HTTP/3 connections that browsers and other clients make to a site served through [Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/).

Hybrid [X25519MLKEM768](/x25519mlkem768/) is the default on every plan for TLS 1.3 and [HTTP/3 when the client offers it](https://developers.cloudflare.com/ssl/post-quantum-cryptography/). Certificates are ECDSA or RSA from public certificate authorities, [so authentication is classical](https://developers.cloudflare.com/ssl/reference/certificate-authorities/). Classical key agreement cannot be disabled for visitors.

{: .guidance }
> Keep TLS 1.3 on under **SSL/TLS > Edge Certificates**; there is ["no separate post-quantum setting"](https://blog.cloudflare.com/post-quantum-visibility/).

## What to know

- **See who uses it:** `ClientTLSKeyExchangeGroup` in the HTTP requests Logpush dataset, or the TLS Key Exchange card [under **Observability > Analytics > HTTP Traffic**](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).
- **Same for other products:** Workers custom domains and `*.workers.dev`, Pages, R2 public buckets, Stream, Images, API Shield, the Cloudflare API and dashboard, and the [browser-to-edge leg of Access self-hosted applications](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).
- **Coming next:** [Merkle Tree Certificates](/merkle-tree-certificates/), with [first issuance targeted for early 2027](https://blog.cloudflare.com/project-quantum-leap/).

## Proofs

```proof
cloudflare-https
cloudflare-pq-test
```
