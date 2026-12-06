---
title: Cloudflare Workers
description: Inbound connections, outbound fetch() and the Web Crypto API in the Workers runtime.
vendor: Cloudflare
website: https://developers.cloudflare.com/workers/
---

[Cloudflare Workers](https://developers.cloudflare.com/workers/) runs customers' JavaScript and WebAssembly code on Cloudflare's network, answering requests and calling other servers with `fetch()`.

Requests reach a Worker over Cloudflare's [visitor connections](/cloudflare/visitor-connections/), so inbound key agreement is hybrid [X25519MLKEM768](/x25519mlkem768/) by [default when the client supports it](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/). Outbound `fetch()` to third-party servers follows the zone's [origin connection](/cloudflare/origin-connections/) settings: hybrid key agreement is preferred when the destination supports it. Web Crypto has offered [ML-KEM](/ml-kem/) (768 and 1024) and [ML-DSA](/ml-dsa/) (44, 65, 87) behind the `webcrypto_modern_algorithms` compatibility flag since [2026-10-01](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/).

{: .guidance }
> Add `"compatibility_flags": ["webcrypto_modern_algorithms"]` to `wrangler.jsonc` to use ML-KEM and ML-DSA in `crypto.subtle`.

## What to know

- **Web Crypto is pure, not hybrid,** and follows a draft that ["may change as the draft evolves"](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#web-crypto-modern-algorithms). ML-KEM-512 is not supported. Test with [`SubtleCrypto.supports()`](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/).
- **Hybrid-only `fetch()`:** the zone compliance requirement **Post-quantum hybrid** (`["pqh"]`) covers `fetch()` from Workers, and destinations that can't comply ["will return `525`"](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/). Cloudflare advises against it if any service your Workers connect to lacks support.
- **TCP sockets:** Cloudflare hasn't said what key agreement [outbound TCP sockets](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/) (`connect()` and `startTls()`) use.
