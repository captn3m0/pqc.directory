---
title: strongSwan
icon: strongswan
description: IPsec implementation with an IKEv2 daemon that supports ML-KEM through multiple key exchanges.
vendor: strongSwan
website: https://www.strongswan.org/
purl: pkg:generic/strongswan
---

[strongSwan](https://www.strongswan.org/) is an IPsec implementation. Its IKEv2 daemon supports ML-KEM through multiple key exchanges.

Since 6.0.0 (2024-12-03), hybrid [ML-KEM](/ml-kem/) is available as an extra key exchange after an initial classical one (RFC 9370), for example `x25519-ke1_mlkem768`. You have to add it to the proposal. [ML-DSA](/ml-dsa/) signatures are listed in [`NEWS`](https://github.com/strongswan/strongswan/blob/e7573555010415c0e743dbaed72cf77a98d406b4/NEWS) for 6.2.0, which isn't released. The newest release is [6.1.0](https://github.com/strongswan/strongswan/releases) (2026-09-07), and it has no ML-DSA entry.

{: .guidance }
> To require the ML-KEM round, list `ke1_mlkem768` or `ke1_mlkem1024` in every proposal and do not add `ke1_none`, for example `x25519-ke1_mlkem768`.

## What to know

- **Example `swanctl.conf`**, composed from the [documented keywords](https://docs.strongswan.org/docs/latest/config/proposals.html):

```
proposals = aes256gcm16-prfsha384-x25519-ke1_mlkem768
esp_proposals = aes256gcm16-x25519-ke1_mlkem768
```

- **A plugin must provide ML-KEM:** `botan`, `wolfssl`, `openssl` (via AWS-LC, or OpenSSL 3.5+ from 6.0.2) or `ml`.
- **Both peers need RFC 9370** (strongSwan from 6.0.0). A peer offering no ML-KEM round has no proposal in common and the exchange fails.
- **You can't drop classical entirely.** For [IKEv2](/ikev2/) "an initial classic key exchange is necessary", and a pure ML-KEM exchange isn't documented.
