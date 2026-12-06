---
title: Signal
icon: signal
description: PQXDH for session setup and the Triple Ratchet with SPQR for ongoing messages, and what each protects.
vendor: Signal Messenger
website: https://signal.org/
alternate_urls: /pqxdh
---

[Signal](https://signal.org/) is an end-to-end encrypted messaging and calling app, run by the Signal Foundation.

Signal uses hybrid key agreement both when a session starts and for the messages after it. Session setup uses PQXDH, which combines X25519 with CRYSTALS-Kyber, announced on 2023-09-19 as ["already supported in the latest versions of Signal's client applications"](https://signal.org/blog/pqxdh/). Ongoing messages add the Sparse Post-Quantum Ratchet (SPQR), a hybrid using [ML-KEM](/ml-kem/) 768, announced on 2025-10-02; Signal is ["rolling it out slowly and carefully"](https://signal.org/blog/spqr/). There is nothing to turn on.

Authentication is classical: ["Authentication in PQXDH is not quantum-secure."](https://signal.org/docs/specifications/pqxdh/) You can't disable classical key agreement, since both protocols mix classical and post-quantum secrets.

{: .blocked }
> Enforcing SPQR for all sessions waits until all clients support it, with no date given.

## What to know

- **Recorded messages, not live attacks.** PQXDH "protects messages exchanged on Signal against the threat of a future quantum computer" but "is not designed to provide protection against active quantum attackers."
- **SPQR can be downgraded per session.** It falls back if the other side's app lacks support, and that is locked in after the first exchange. Signal says it will "eventually (once all clients support the new protocol) roll out a code change that enforces SPQR for all sessions, and that archives all sessions which don't yet have that protection."

## Proofs

```proof
signal-https
```
