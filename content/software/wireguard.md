---
title: WireGuard
icon: wireguard
description: VPN with a fixed X25519 handshake; no post-quantum key agreement, with a 256-bit pre-shared key as the upstream mitigation.
vendor: WireGuard
website: https://www.wireguard.com/
purl: pkg:generic/wireguard
---

[WireGuard](https://www.wireguard.com/) is a VPN with a [fixed handshake](https://www.wireguard.com/protocol/). Every handshake uses [X25519](/x25519/) for key agreement and peer authentication, with no negotiation and no setting to change it.

That makes WireGuard classical. A post-quantum WireGuard v2 protocol is planned: on 2026-12-02 the maintainer wrote "I've already begun investigating updating the protocol for a WireGuard v2", with no release date.

## Mitigation

If you can share a key with each peer out of band, set a 256-bit pre-shared key on every peer, as the maintainer [suggests](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html). Generate it with [`wg genpsk`](https://git.zx2c4.com/wireguard-tools/plain/src/man/wg.8):

```
wg genpsk > peer.psk
wg set wg0 peer <base64-public-key> preshared-key peer.psk
```

If you can't share keys offline, [Rosenpass](https://rosenpass.eu/) runs a post-quantum key exchange alongside the tunnel and feeds the result into the pre-shared key. [Tailscale](/tailscale/) extends the handshake itself.
