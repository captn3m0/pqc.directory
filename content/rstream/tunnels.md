---
title: rstream tunnels
description: Hybrid key exchange for clients connecting to a service through a managed rstream tunnel.
vendor: rstream
website: https://rstream.io/
---

[rstream](https://rstream.io/) publishes services through outbound tunnels. A client connecting to a published HTTPS endpoint negotiates TLS with the rstream edge.

A project administrator can [require hybrid key exchange](https://rstream.io/docs/security/access-policies#post-quantum-key-exchange) on that connection. With [TLS passthrough](https://rstream.io/docs/tunnels/tunnel-protocols), the client negotiates directly with the origin, which sets its own policy.

## Versions

| Change | Date |
| --- | --- |
| Project policy for HTTPS, TLS and QUIC connections terminated at the edge | [2026-04-11](https://rstream.io/changelog/post-quantum-tls-policy) |

## Configuration

The project setting **Post-quantum key exchange** applies across tunnels.

- `preferred` allows a classical fallback when the client and the edge share no hybrid group.
- `required` enforces [TLS 1.3](/tls-1.3/) and rejects clients without a compatible hybrid group. The saved minimum TLS version can still read TLS 1.2.

For projects that also publish [DTLS tunnels](https://rstream.io/docs/security/access-policies#transport-compatibility), `required` needs DTLS 1.3 with [X25519MLKEM768](/x25519mlkem768/). Restricting the project to the P-256 and P-384 hybrid groups rules out DTLS.