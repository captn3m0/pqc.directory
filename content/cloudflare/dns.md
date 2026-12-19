---
title: Cloudflare DNS
description: DNSSEC signing for hosted zones, validation on the 1.1.1.1 resolver, and Registrar.
vendor: Cloudflare
website: https://developers.cloudflare.com/dns/
---

[Cloudflare DNS](https://developers.cloudflare.com/dns/) hosts DNS zones and signs them with DNSSEC, and its 1.1.1.1 resolver validates DNSSEC signatures for clients.

Since 2026-09-10 the 1.1.1.1 resolver validates [ML-DSA](/ml-dsa/)-44 signatures by default. When a parent zone signals a post-quantum algorithm, the resolver requires a valid ML-DSA-44 path and doesn't [fall back to a classical one](https://blog.cloudflare.com/post-quantum-dnssec-1111/). Hosted zones are still [classical](https://developers.cloudflare.com/dns/dnssec/), signed only with DNSSEC algorithm 13, [ECDSA P-256](/ecdsa-p256/) with SHA-256. ML-DSA-44 signing for hosted zones and matching DS record support in Cloudflare Registrar are planned, with no date.

{: .guidance }
> Nothing to enable on 1.1.1.1; [test with `dig @1.1.1.1 valid.mldsa44.dnstest.dev +dnssec`](https://blog.cloudflare.com/post-quantum-dnssec-1111/).

## Proofs

```proof
one-one-one-one-doh
```
