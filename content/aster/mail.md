---
title: Aster Mail
description: End-to-end encrypted email from Aster Privacy, with a hybrid P-256 and ML-KEM-768 key exchange between Aster accounts.
vendor: Aster Privacy
website: https://astermail.org
---

[Aster Mail](https://astermail.org) is a hosted email service from Aster Privacy. Its apps for web, desktop and Android encrypt mail on the device, and the encryption code for those apps, Aster Bridge and aster-crypto is public under AGPL-3.0.

Between Aster accounts, mail is end-to-end encrypted with a hybrid key exchange that combines [P-256](/ecdsa-p256/) ECDH and [ML-KEM-768](/ml-kem/). Signatures use [Ed25519](/ed25519/) and P-256 ECDSA, which are classical. Mail to other providers is standard email unless it is encrypted with OpenPGP, and the [README](https://github.com/Aster-Privacy/Aster-Mail) says post-quantum protection "applies only between Aster accounts".

## Cryptographic operations

- **Mail between Aster accounts:** keys are set up with X3DH and a Double Ratchet. The key exchange is a post-quantum hybrid of [P-256](/ecdsa-p256/) ECDH and [ML-KEM-768](/ml-kem/); [Aster](https://astermail.org/crypto) says "an attacker would need to break both". Messages and subject lines are encrypted with AES-256-GCM.
- **Signatures between Aster accounts:** [Ed25519](/ed25519/) and P-256 ECDSA, [classical](https://github.com/Aster-Privacy/Aster-Mail).
- **Mail to other providers:** standard email. With OpenPGP turned on, and when the recipient publishes a key, the message is encrypted with OpenPGP, which uses Ed25519 and Curve25519, both classical.
- **Stored mail:** encrypted on Aster's servers with the recipient's public key. Aster has not published which algorithm protects stored mail at rest beyond this.
- **Independent review:** [not yet audited](https://astermail.org/crypto); an independent audit of the cryptography is planned for 2027.

## Versions

Aster has not published the release or date when the hybrid key exchange started.

## Configuration

- Enabling: nothing to do between Aster accounts. If a recipient's app has no post-quantum key yet, [Aster asks the sender](https://astermail.org/crypto) before it sends with classical encryption only.
- OpenPGP for mail to other providers is off by default. To let people outside Aster find a public key, WKD or keyserver publishing is turned on in Settings, Encryption; [both are off by default](https://github.com/Aster-Privacy/Aster-Mail).
- Disabling classical: not applicable. The key exchange is hybrid, so the classical P-256 part is always included.

## Vendor commitments

- No dated post-quantum roadmap published. An independent cryptography audit is [planned for 2027](https://astermail.org/crypto).
