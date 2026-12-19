---
title: GitHub SSH
description: SSH access to Git repositories on GitHub.
vendor: GitHub
website: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
---

[GitHub SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) is how Git clients reach GitHub over SSH for operations such as clone and push.

Two hybrid key exchanges are on by default: [sntrup761x25519-sha512](/sntrup761x25519-sha512/) since 2025-09-17 and [mlkem768x25519-sha256](/mlkem768x25519-sha256/) since 2026-10-14. A client that prefers one gets it with no configuration. Neither is offered in the [United States region of GHE.com](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/). Host keys and user keys are classical, and GitHub hasn't announced a post-quantum key type.

{: .target }
> 2027-01-13: `diffie-hellman-group-exchange-sha256` and the SHA-1 `ssh-rsa` signature type are removed.

{: .guidance }
> To see what was negotiated, run `ssh -v git@github.com exit 2>&1 | grep 'kex: algorithm:'`.

## What to know

- **Your client decides.** There's nothing to turn on at GitHub; the client must support and prefer a hybrid. GitHub names OpenSSH 9.0 or newer for [sntrup761x25519-sha512](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/). Check yours with `ssh -Q kex`.
- **Hybrid-only clients** can restrict themselves with OpenSSH `KexAlgorithms` (see [OpenSSH](/openssh/)), but can't connect to the United States region of GHE.com.
- **Removals:** `diffie-hellman-group-exchange-sha256` and SHA-1 `ssh-rsa` signatures, including `ssh-rsa-cert-v01@openssh.com` certificates, go on [2027-01-13](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/), after brownouts on 2026-11-04 and 2026-12-09. RSA keys uploaded after 2026-10-14 "must be at least 3072 bits in size, both for signing and authentication".
- **Post-quantum user keys** need a type such as [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/). GitHub has not said whether it will accept one.

## Proofs

```proof
github-ssh
```
