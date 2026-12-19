---
title: Android
icon: android
description: Post-quantum signatures in the Android platform, including the Android 17 ML-DSA statement, Keystore and Play app signing.
vendor: Google
website: https://developer.android.com/
---

[Android](https://developer.android.com/) is Google's mobile operating system.

Android 17 brings [ML-DSA](/ml-dsa/) to Android Verified Boot, KeyMint certificate chains and Android Keystore, which exposes ML-DSA-65 and ML-DSA-87. Google announced this on 2026-03-25. Google Play will generate hybrid signature blocks that combine classical and ML-DSA keys. Key encapsulation is on the roadmap for KeyMint, Key Attestation and [Remote Key Provisioning, with no algorithm named](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/).

{: .progress }
> "Android 17 marks the first phase of Android's post-quantum transition."

## What to know

- **Keystore:** ML-DSA-65 and ML-DSA-87 keys come from `KeyPairGenerator`, with signatures created "entirely within the device's secure hardware".
- **App signing:** during the Android 17 cycle Play generates ML-DSA keys for new apps and opted-in existing apps; later developers choose their own keys. Play will prompt upgrades "at least every two years".
- **TLS from apps is opt-in.** Upstream Conscrypt supports hybrid [X25519MLKEM768](/x25519mlkem768/) and pure `MLKEM1024`, but ["`X25519`, `P-256` and `P-384` are enabled by default."](https://github.com/google/conscrypt/blob/dbd45d1b1d69eaacaa2027660ea857a43b230e28/CAPABILITIES.md) An app can set its own list with `SSLParameters::setNamedGroups` or `jdk.tls.namedGroups`; there's no platform-wide setting documented.
- **Which release has them:** Android ships Conscrypt via [Mainline and may differ from upstream](https://github.com/google/conscrypt/blob/dbd45d1b1d69eaacaa2027660ea857a43b230e28/README.md), and Android's documentation doesn't say which platform release offers the hybrid group.
