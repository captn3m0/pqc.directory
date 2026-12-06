---
title: Tailscale
icon: tailscale
description: Mesh VPN built on WireGuard with a hybrid ML-KEM-768 handshake between up-to-date clients since v1.106.
vendor: Tailscale
website: https://tailscale.com/
purl: pkg:github/tailscale/tailscale
---

[Tailscale](https://tailscale.com/) is a mesh VPN built on WireGuard.

Between two devices that both run v1.106 or later (released 2026-12-02), key agreement is a hybrid of [X25519](/x25519/) and ML-KEM-768 by default. Older peers fall back to the [classical WireGuard handshake](https://tailscale.com/blog/pqc-key-exchange). The control plane, between a device and the coordination server, is still classical, and so are signatures (Tailnet Lock uses Ed25519, `tailscale cert` an ECDSA P-256 key).

{: .guidance }
> Update every device in the tailnet to v1.106 or later; the documentation says "you don't need to change any configuration".

## What to know

- **Check a connection:** from v1.106.4 ([2026-12-03](https://tailscale.com/changelog)), `tailscale status --verbose` shows `hybrid-pq`, and `tailscale status --json` shows `"Protocol": "wg-v1-ts-pqh-v1"`.
- **You can't turn classical off.** No setting removes the X25519 part or refuses a peer that falls back to the standard handshake.
- **Coming next:** [Tailscale says](https://tailscale.com/docs/concepts/post-quantum-cryptography) it "is working on adding post-quantum key exchange to this connection" (the control plane), with no date.
