---
title: WireGuard protocol
icon: wireguard
description: What the WireGuard handshake relies on, and the upstream post-quantum statements.
---

[WireGuard](https://www.wireguard.com/) is a VPN protocol that uses a small fixed set of cryptographic algorithms. Its handshake is [`Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`](https://www.wireguard.com/protocol/), and [Curve25519](/x25519/) is used "for ECDH", so there is no algorithm negotiation.

Key agreement and peer authentication are classical. On 2026-12-02 the maintainer wrote "I've already begun investigating updating the protocol for a WireGuard v2", and gave no release date.

## Mitigation

Use WireGuard's 256-bit pre-shared key; [the maintainer wrote on 2026-12-02](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) that if you're worried, "you might consider using it". [The known-limitations page](https://www.wireguard.com/known-limitations/) suggests running "a truly post-quantum handshake on top of WireGuard" and inserting that key into the pre-shared key slot. Commands are on the [WireGuard software page](/wireguard/).
