---
title: Cloudflare origin connections
description: TLS from Cloudflare to customer origin servers, including ML-DSA certificates and a setting that allows only hybrid key agreement.
vendor: Cloudflare
website: https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/
---

An origin server is the customer's own web server. [Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/) connects to it over TLS to fetch content that is not in its cache.

Hybrid [X25519MLKEM768](/x25519mlkem768/) is the default on all plans when the [origin supports it over TLS 1.3](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/). [ML-DSA](/ml-dsa/) certificates are available in both directions since 2026-07-29, through Authenticated Origin Pulls and Custom Origin Trust Store, and [both need configuration](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/). Origin CA certificates and the shared Global Authenticated Origin Pulls certificate are still classical or unstated; ML-DSA for the latter "will be prioritized at a later date", with no [date given](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/).

{: .guidance }
> To allow only hybrid key agreement, set the zone's compliance requirement to **Post-quantum hybrid** (API value `["pqh"]`).

## What to know

- **Test your origin** before turning classical off; origins that can't comply fail with error 525. The setting is under **SSL/TLS > Overview > Origin connection & post-quantum encryption**.

```
bssl client -connect <YOUR_ORIGIN>:443 -curves X25519MLKEM768
```

- **ML-DSA certificates:** generate the CA and leaf with OpenSSL 3.5.0 or later, seed-only keys, then upload the CA to Custom Origin Trust Store (needs [Advanced Certificate Manager](https://blog.cloudflare.com/post-quantum-authentication-to-origins/)) or the client certificate to Authenticated Origin Pulls. A trust store upload ["replaces the default publicly trusted CAs for the zone"](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/).

```
openssl genpkey -algorithm mldsa44 \
  -provparam ml-dsa.output_formats=seed-only -out ca.key
```

- **Classical authentication** has no single switch: trust only ML-DSA certificate authorities on each side.
- **Tunnel origins** aren't covered here; see [Tunnel](/cloudflare/tunnel/).
