---
title: Apple platforms
description: TLS hybrid key agreement via URLSession and Network framework, CryptoKit ML-KEM, X-Wing and ML-DSA, and Safari, from OS version 26.
vendor: Apple
website: https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web
---

[Apple's platform cryptography](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) covers the TLS stack that apps get through URLSession and the Network framework, and the CryptoKit library that developers call directly.

Apps that use URLSession or the Network framework get hybrid [X25519MLKEM768](/x25519mlkem768/) by default in [TLS 1.3](https://support.apple.com/en-us/122756) from iOS 26, iPadOS 26, macOS Tahoe 26 and visionOS 26, and the Platform Security guide says the same for tvOS 26 and watchOS 26. Custom networking stacks don't get it [automatically](https://developer.apple.com/videos/play/wwdc2025/314/), and Safari "and other built-in apps" are "rolling out" support, with no version given. Apple doesn't document post-quantum certificates in TLS or a setting to disable classical key agreement.

{: .guidance }
> Apps need nothing beyond URLSession or Network framework; servers must support X25519MLKEM768.

## What to know

- **Some old servers break.** Apple warns devices "may fail to connect to some legacy servers due to an incorrect TLS implementation that fails to read large ClientHello messages."
- **Check a server** from macOS Tahoe 26. A supporting server returns `Negotiated TLS key exchange group (name): X25519MLKEM768`:

```
nscurl --tls-diagnostics https://test.example
```

- **CryptoKit** has [`MLKEM768`, `MLKEM1024`](https://developer.apple.com/documentation/cryptokit/mlkem768), the hybrid `XWingMLKEM768X25519` (X-Wing), and [ML-DSA](/ml-dsa/) as `MLDSA65` and `MLDSA87`, from 26.0. An app has to call these itself. ML-DSA-44 is not listed.
- **Hybrid signatures are up to the app.** Apple says "For quantum-secure signing, you should use Post-quantum Hybrid Signatures", and the ML-DSA API "can be used to build post-quantum hybrid signatures at the application code level".
