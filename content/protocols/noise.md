---
title: Noise Protocol Framework
description: Where post-quantum key exchange fits into Noise handshakes, and which Noise users have moved.
alternate_urls: /noise-protocol, /noise-framework
---

The [Noise Protocol Framework](https://noiseprotocol.org/noise.html) is a recipe for building secure channel handshakes, and each protocol picks a named pattern such as `Noise_XX_25519_ChaChaPoly_SHA256`. Both key exchange and peer authentication use [X25519](/x25519/) or X448.

The current revision, 34 of 2018-07-11, has no post-quantum mechanism and no KEM. An unofficial [`hfs` modifier](https://github.com/noiseprotocol/noise_hfs_spec) adds a KEM next to the DH function, and the [Post Quantum Noise](https://eprint.iacr.org/2022/539) paper converts patterns to KEM-based ones, but neither is part of the framework. Each protocol built on Noise has to adopt a post-quantum variant itself.

## Who has moved

| Protocol | Handshake | Post-quantum |
|---|---|---|
| [WireGuard](/wireguard-protocol/) | [`Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`](https://www.wireguard.com/protocol/) | {red}classical; a v2 protocol is under investigation |
| [Lightning](https://github.com/lightning/bolts/blob/master/08-transport.md) | `Noise_XK_secp256k1_ChaChaPoly_SHA256` | {red}classical |
| [libp2p](https://github.com/libp2p/specs/blob/master/noise/README.md) | `Noise_XX_25519_ChaChaPoly_SHA256` | {red}classical |
| [I2P ECIES](https://i2p.net/en/docs/specs/ecies-hybrid) | `Noise_IKhfselg2_25519+MLKEM<variant>_ChaChaPoly_SHA256` | {orange}hybrid with X25519 and `ML-KEM-768` recommended; "implementation, testing, and rollout in progress" |
