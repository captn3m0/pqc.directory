---
title: DNSSEC
description: Where post-quantum signatures fit into DNSSEC.
alternate_urls: /dns
---

DNSSEC adds signatures to DNS records so a resolver can check that an answer was not altered. It has no key agreement.

The widely used [algorithm numbers](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml) are classical: 8 (RSA with SHA-256), 13 ([ECDSA P-256](/ecdsa-p256/)) and 15 ([Ed25519](/ed25519/)). Algorithm 18 is assigned to [ML-DSA-44](/ml-dsa/) against an [Internet-Draft](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/), with status MAY for both signing and validating. [Cloudflare's 1.1.1.1 resolver](https://blog.cloudflare.com/post-quantum-dnssec-1111/) has validated ML-DSA-44 signatures since 2026-09-10. A [draft transition plan](https://www.ietf.org/archive/id/draft-jabley-dnsop-pq-dnssec-transition-00.html) from 2026-12-18 sets out four phases, with no dates.

{: .blocked }
> No post-quantum DNSSEC algorithm is specified in an RFC.

## What to know

- **Size:** an ML-DSA-44 public key is 1312 octets and a signature 2420 octets.
- **Downgrade:** validators that accept any single valid path can be made to accept a forged classical signature on a zone signed with both. [The draft](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/) says this doesn't apply if the validator accepts no quantum-vulnerable algorithms, the zone is signed only with ML-DSA-44, or the validator "insists on the presence of a valid ML-DSA-44 RRSIG when the availability is advertised in the zones DS".
- **1.1.1.1 enforces it:** if a parent zone's DS record set contains a post-quantum algorithm, the resolver "requires at least one valid post-quantum validation path; a conventional path is no longer sufficient". Signing of hosted zones and registrar DS support are the next step, not available. See [Cloudflare DNS](/cloudflare/dns/).

## Transition plan

An [individual Internet-Draft](https://www.ietf.org/archive/id/draft-jabley-dnsop-pq-dnssec-transition-00.html) by Joe Abley of Cloudflare, published on 2026-12-18, proposes moving DNSSEC to post-quantum signatures in four phases. It has not been adopted by the DNSOP working group, and it does not pick an algorithm, change the protocol or give dates.

| Phase | What happens | Who is protected |
|---|---|---|
| 1 | Registries accept DS records for post-quantum algorithms | Nobody |
| 2 | Zones are signed with both a classical and a post-quantum algorithm | Nobody |
| 3 | Resolvers that opt in require the post-quantum signature when the DS record lists one | Users of those resolvers |
| 4 | Zones drop the classical algorithm | Every resolver that supports the post-quantum algorithm |

- Protection "arrives from the top down": nothing is protected until the root zone and the top-level domain are signed with a post-quantum algorithm.
- Post-quantum signatures are large (2420 bytes for ML-DSA-44), so the plan expects more DNS over TCP. A [companion draft](https://datatracker.ietf.org/doc/draft-jabley-dnsop-selective-rrsig/) lets servers leave them out of UDP responses.
- In phase 4, resolvers that do not support the new algorithm treat the zone as unsigned.
- **Unbound:** its `harden-algo-downgrade` setting is "off by default", and [the transition draft notes](https://www.ietf.org/archive/id/draft-jabley-dnsop-pq-dnssec-transition-00.html) that it "applies to every algorithm, not only to post-quantum ones", so it is not the phase 3 policy.

## Algorithm numbers

| Number | Mnemonic | Algorithm | Status in the IANA registry |
|---|---|---|---|
| 18 | `MLDSA44` | ML-DSA-44 | [draft-westerbaan-dnssec-mldsa-03](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/); MAY sign, MAY validate |
| 19 | `MTLMLDSA44` | MTL-ML-DSA-44 | draft-kaizer-dnsop-ml-dsa-mtl-dnssec-05; MAY sign, MAY validate |

No hybrid or composite DNSSEC algorithm is in the registry.
