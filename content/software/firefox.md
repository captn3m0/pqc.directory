---
title: Firefox
icon: firefox
description: Hybrid X25519MLKEM768 key agreement by Firefox version on desktop and Android, HTTP/3 and WebRTC, the policies and preferences that control it.
vendor: Mozilla
website: https://www.firefox.com/
alternate_urls: /ff
---

[Firefox](https://www.firefox.com/) is Mozilla's web browser, which makes TLS, HTTP/3 and WebRTC connections.

Hybrid [X25519MLKEM768](/x25519mlkem768/) (Mozilla writes `mlkem768x25519`) has been the default for TLS on desktop since [Firefox 132](https://www.mozilla.org/en-US/firefox/132.0/releasenotes/). HTTP/3 followed in Firefox 135 or 136; the sources differ ([bug 1941041](https://bugzilla.mozilla.org/show_bug.cgi?id=1941041)). Firefox for Android 145 lists TLS 1.3 and HTTP/3, and Firefox 146 sends an ML-KEM key [share in the WebRTC DTLS 1.3 handshake](https://www.mozilla.org/en-US/firefox/146.0/releasenotes/). Certificates are classical.

{: .guidance }
> For ML-KEM-1024, set the policy `CNSA2KeyAgreementEnabled` to `true`.

## What to know

- **ML-KEM-1024** isn't offered by default. The [`CNSA2KeyAgreementEnabled`](https://firefox-admin-docs.mozilla.org/reference/policies/cnsa2keyagreementenabled/) policy turns it on from Firefox 154 (not ESR).
- **Turning the hybrid off:** set the policy `PostQuantumKeyAgreementEnabled` to `false`. Mozilla says to do this "only ... as a temporary workaround" for a middlebox, proxy or legacy server that can't handle the ClientHello. It covers TLS, HTTP/3 and WebRTC.
- **Turning classical off:** no documented setting removes classical [groups or refuses servers that select one](https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/).
- **Retrying without ML-KEM:** after repeated failed connections, Firefox has sent a ClientHello without the hybrid key share. [Bug 2008597](https://bugzilla.mozilla.org/show_bug.cgi?id=2008597) removes that, flagged fixed for Firefox 151 but with a revert in its history.
