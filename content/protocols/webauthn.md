---
title: WebAuthn and FIDO
icon: webauthn
description: Which signature algorithms a relying party can request in WebAuthn, and where post-quantum COSE algorithms stand in the W3C and FIDO specifications.
alternate_urls: /fido, /fido2, /passkeys, /passkey
---

[WebAuthn](https://www.w3.org/TR/webauthn-3/) is the web standard for passkeys and security keys. It has signatures only and no key agreement.

A relying party picks algorithms with COSE identifiers in `pubKeyCredParams`, and the specification says it "SHOULD include at least" `-8` (EdDSA), `-7` (ES256) and `-257` (RS256). [ML-DSA](/ml-dsa/) has identifiers too: `-48` (ML-DSA-44), `-49` (ML-DSA-65) and `-50` (ML-DSA-87), registered by [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html) (May 2026). [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) (2026-08-25) and [CTAP 2.3](https://fidoalliance.org/specs/fido-v2.3-ps-20260226/fido-client-to-authenticator-protocol-v2.3-ps-20260226.html) don't mention ML-DSA. Passkeys in use today are mostly [ECDSA P-256](/ecdsa-p256/).

{: .blocked }
> A passkey can only use ML-DSA when both the site and the authenticator support it; no browser or platform vendor has stated support, and 1Password is the one authenticator that has.

## What to know

- **Today's passkeys:** Filippo Valsorda [argues](https://abyssdomain.expert/@filippo/117733696575823534) that they "are fine" for now, because "attackers can't get the public key without breaking TLS". A site would "need to invalidate and rotate all passkey records if you learn your database got popped".
- **Authenticators:** 1Password [supports ML-DSA passkeys](https://1password.com/blog/post-quantum-passkeys) from version 8.12.44 (announced 2026-10-20), created only "for websites that support ML-DSA for passkeys". Yubico has a next-generation YubiKey in beta that it says supports passkeys based on ML-DSA; see [YubiKey](/yubico/yubikey/).
- **The relying party decides:** listing only `-48` accepts only ML-DSA-44 credentials, and an authenticator that can't make one fails the request.
- **Size:** ML-DSA-44, -65 and -87 public keys are 1312, 1952 and 2592 octets, and signatures 2420, 3309 and 4627 octets.
- **Coming next:** pull request [2437](https://github.com/w3c/webauthn/pull/2437), "Support Algorithm Migration", is open in [`w3c/webauthn`](https://github.com/w3c/webauthn/issues).
