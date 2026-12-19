---
title: SourceHut
icon: sourcehut
description: SSH access to Git repositories on git.sr.ht.
vendor: SourceHut
website: https://sourcehut.org/
---

[SourceHut](https://sourcehut.org/) is a software forge that hosts Git and Mercurial repositories, with git.sr.ht as its Git service.

SourceHut hasn't published a key exchange list or any post-quantum statement for git.sr.ht. Its published host keys are RSA, ECDSA (P-256) and Ed25519, [all classical](https://man.sr.ht/git.sr.ht/), and pushing requires [SSH keys](https://man.sr.ht/tutorials/set-up-account-and-git.md). The proof below shows what the server actually offers.

## Mitigation

Key exchange is negotiated by your SSH client; see [OpenSSH](/openssh/) for the settings that prefer a hybrid.

## Proofs

```proof
sourcehut-ssh
```
