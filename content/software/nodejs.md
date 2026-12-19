---
title: Node.js
icon: nodedotjs
description: JavaScript runtime that bundles its own copy of OpenSSL.
vendor: OpenJS Foundation
website: https://nodejs.org/
purl: pkg:generic/nodejs
alternate_urls: /node, /node.js
---

[Node.js](https://nodejs.org/) is a JavaScript runtime. Official builds bundle their own copy of [OpenSSL](/openssl/).

[Releases with OpenSSL 3.5](https://nodejs.org/dist/index.json) (24.5.0 and later, and 22.20.0 and later) offer the hybrid group [X25519MLKEM768](/x25519mlkem768/) in [TLS 1.3](/tls-1.3/) by default. [`node:crypto`](https://nodejs.org/api/crypto.html) has [ML-DSA](/ml-dsa/) keys from 24.6.0, [ML-KEM](/ml-kem/) from 24.7.0 (with `crypto.encapsulate()` and `crypto.decapsulate()`) and [SLH-DSA](/slh-dsa/) from 24.8.0.

{: .guidance }
> To require the hybrid group, set `ecdhCurve: 'X25519MLKEM768'`; peers without it fail the handshake.

## What to know

- **Check which OpenSSL you have** with `node --print process.versions.openssl`. Distribution packages built against the system OpenSSL may differ from the bundled version.
- **A program that sets [`ecdhCurve`](https://nodejs.org/api/tls.html) overrides the default.** Include the hybrid group in its list:

```js
tls.connect({ host: 'example.com', port: 443, ecdhCurve: 'X25519MLKEM768:X25519' });
```

## Proofs

```proof
node-lts-slim
```
