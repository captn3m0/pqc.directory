---
title: Cloudflare WAN and IPsec
description: IKEv2 tunnels from customer routers to Cloudflare, and the Cloudflare One Appliance.
vendor: Cloudflare
website: https://developers.cloudflare.com/cloudflare-wan/
---

[Cloudflare Magic WAN](https://developers.cloudflare.com/cloudflare-wan/) joins a company's offices, data centres and devices into one network over IPsec and other tunnels that end at Cloudflare.

For third-party routers, Magic WAN offers a hybrid of ML-KEM-768 or ML-KEM-1024 with classical Diffie-Hellman group 20 (P-384) in [IKEv2](/ikev2/). It has been generally available since 2026-04-30, and the customer's router must [support it and be configured for it](https://developers.cloudflare.com/cloudflare-wan/reference/gre-ipsec-tunnels/). The Cloudflare One Appliance uses hybrid [X25519MLKEM768](/x25519mlkem768/) from [appliance version 2026.2.0](https://blog.cloudflare.com/post-quantum-sase/). Authentication is by pre-shared key, and Cloudflare lists signatures as ["Not yet"](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).

{: .guidance }
> Configure the router's IKE proposal with ML-KEM-768 (or ML-KEM-1024) as an additional key exchange to DH group 20, with IKEv2 fragmentation enabled.

## What to know

- **Router support:** it must support `IKE_INTERMEDIATE` and `IKE_FOLLOWUP_KE` (RFC 9370). Validated devices are Cisco 8000 Series Secure Routers on IOS XR 26.1.1 (ML-KEM-1024) and Fortinet FortiOS 7.6.6+ (ML-KEM-768 and ML-KEM-1024).
- **Turning classical off:** there's no setting on Cloudflare's side; propose only the hybrid method from your router.
- **Downgrade protection** is in beta: ask the account team to enable `ipsec_downgrade_protection`. It will be enabled for all accounts "after sufficient beta testing" ([2026-09-29, no date](https://blog.cloudflare.com/ipsec-downgrade-protection/)).
- `NULL` encryption "eliminates post-quantum protections".
