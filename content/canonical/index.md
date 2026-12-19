---
title: Canonical Launchpad
icon: canonical
description: Git hosting on Launchpad, run by Canonical, and what Canonical documents about its SSH access.
vendor: Canonical
website: https://launchpad.net/
---

[Launchpad](https://launchpad.net/) is the software hosting service run by Canonical, with Git repositories served at `git.launchpad.net`.

Canonical hasn't published a key exchange list or anything about post-quantum for SSH or HTTPS access; the proof below shows what the SSH server offers. User keys can be RSA, ECDSA or Ed25519, all classical, and no post-quantum user key such as [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) is [documented](https://documentation.ubuntu.com/launchpad/user/how-to/import-ssh-keys/). The [published host key is RSA](https://documentation.ubuntu.com/launchpad/user/reference/ssh-fingerprints/).

## Proofs

```proof
launchpad-ssh
```
