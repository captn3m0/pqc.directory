---
title: Google Chrome
icon: googlechrome
description: Hybrid key agreement by Chrome version, the enterprise policies that control it, ML-DSA in private PKI and Merkle Tree Certificate testing.
vendor: Google
website: https://www.google.com/chrome/
alternate_urls: /chromium
---

[Chrome](https://www.google.com/chrome/) is Google's web browser, which makes TLS connections to websites and decides which certificate authorities it trusts.

Chrome on desktop has used hybrid [X25519MLKEM768](/x25519mlkem768/) by default since Chrome 131; before that it used draft Kyber. No setting makes Chrome refuse classical key agreement. Certificates are further behind: Chrome supports [ML-DSA](/ml-dsa/) in private PKI hierarchies from Chrome 150, but won't add post-quantum [X.509 certificates to its public root store](https://googlechrome.github.io/chromerootprogram/cqrp/testing/). [Merkle Tree Certificates](/merkle-tree-certificates/) can be tested in Chrome Canary 152 or later.

{: .target }
> 2027-03-15: Chrome ["intends to stop trusting Certification Authority (CA) keys using ECDSA P-256"](https://blog.google/security/keeping-https-connections-safe-in-chrome/).

## What to know

- **Turning it off:** `PostQuantumKeyAgreementEnabled` (Chrome 116 to 146) and `DevicePostQuantumKeyAgreementEnabled` (ChromeOS, 128 to 146) are deprecated and will be removed ["sometime after Google Chrome version 145"](https://chromium.googlesource.com/chromium/src/+/1bee55211c22b2a08a12c157ac4f7a560ecec4cf/components/policy/resources/templates/policy_definitions/Miscellaneous/PostQuantumKeyAgreementEnabled.yaml). [`WebRtcPostQuantumKeyAgreement`](https://chromium.googlesource.com/chromium/src/+/1bee55211c22b2a08a12c157ac4f7a560ecec4cf/components/policy/resources/templates/policy_definitions/WebRtc/WebRtcPostQuantumKeyAgreement.yaml) covers WebRTC DTLS from Chrome 140.
- **Broken middleboxes:** non-compliant devices ["may disconnect in response to unrecognized options or the resulting larger messages"](https://chromium.googlesource.com/chromium/src/+/1bee55211c22b2a08a12c157ac4f7a560ecec4cf/components/policy/resources/templates/policy_definitions/Miscellaneous/PostQuantumKeyAgreementEnabled.yaml).
- **Android:** the 2024 [Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/6xfaov3Z4yo) planned desktop only and left the strategy for Android open. Whether Chrome on Android offers the group by default today is not stated.
- **Testing MTCs:** in Canary 152 or later, enable `verify-mtcs` and `test-root-store` in `chrome://flags`, then update "PKI Metadata Fastpush" in `chrome://components`. DevTools shows the negotiated key exchange and signature algorithm.
- **Coming next:** production inclusion in the Chrome Quantum-resistant Root Store, "Phase 2", launches ["in 2027"](https://googlechrome.github.io/chromerootprogram/cqrp/testing/).
