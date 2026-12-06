---
title: DNSSEC
description: Where post-quantum signatures fit into DNSSEC.
alternate_urls: /dns
---

DNSSEC adds signatures to DNS records so a resolver can check that an answer was not altered. It has no key agreement.

The widely used [algorithm numbers](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml) are classical: 8 (RSA with SHA-256), 13 ([ECDSA P-256](/ecdsa-p256/)) and 15 ([Ed25519](/ed25519/)). Algorithm 18 is assigned to [ML-DSA-44](/ml-dsa/) against an [Internet-Draft](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/), with status MAY for both signing and validating. [Cloudflare's 1.1.1.1 resolver](https://blog.cloudflare.com/post-quantum-dnssec-1111/) has validated ML-DSA-44 signatures since 2026-09-10.

{: .blocked }
> No post-quantum DNSSEC algorithm is specified in an RFC.

## What to know

- **Size:** an ML-DSA-44 public key is 1312 octets and a signature 2420 octets.
- **Downgrade:** validators that accept any single valid path can be made to accept a forged classical signature on a zone signed with both. [The draft](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/) says this doesn't apply if the validator accepts no quantum-vulnerable algorithms, the zone is signed only with ML-DSA-44, or the validator "insists on the presence of a valid ML-DSA-44 RRSIG when the availability is advertised in the zones DS".
- **1.1.1.1 enforces it:** if a parent zone's DS record set contains a post-quantum algorithm, the resolver "requires at least one valid post-quantum validation path; a conventional path is no longer sufficient". Signing of hosted zones and registrar DS support are the next step, not available. See [Cloudflare DNS](/cloudflare/dns/).

## Algorithm numbers

| Number | Mnemonic | Algorithm | Status in the IANA registry |
|---|---|---|---|
| 18 | `MLDSA44` | ML-DSA-44 | [draft-westerbaan-dnssec-mldsa-03](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/03/); MAY sign, MAY validate |
| 19 | `MTLMLDSA44` | MTL-ML-DSA-44 | draft-kaizer-dnsop-ml-dsa-mtl-dnssec-05; MAY sign, MAY validate |

No hybrid or composite DNSSEC algorithm is in the registry.
