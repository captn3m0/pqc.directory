---
title: Codeberg
icon: codeberg
description: Codeberg, a Git hosting service that runs Forgejo, and its SSH and HTTPS access.
vendor: Codeberg e.V.
website: https://codeberg.org/
---

[Codeberg](https://codeberg.org/) is a non-profit Git hosting service that [runs the Forgejo forge software](https://docs.codeberg.org/getting-started/faq/), which is covered on [Gitea and Forgejo](/gitea/).

Codeberg hasn't published a key exchange list or any post-quantum statement for SSH or HTTPS; the proofs below show what its servers offer. Host keys are RSA, ECDSA and Ed25519, all classical, and a host key of type [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) has been requested in [issue 3336](https://codeberg.org/Codeberg/Community/issues/3336). Forgejo doesn't accept `ssh-mldsa44-ed25519` user keys yet; Codeberg's documentation recommends Ed25519 keys and, for hardware keys, [`ed25519-sk`](https://docs.codeberg.org/security/ssh-key/).

{: .blocked }
> A Forgejo release that accepts `ssh-mldsa44-ed25519` user keys is waiting on pull request [15521](https://codeberg.org/forgejo/forgejo/pulls/15521), open on 2026-12-05.

## Proofs

```proof
codeberg-ssh
codeberg-https
```
