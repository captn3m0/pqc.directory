---
title: Git
icon: git
description: Distributed version control system; delegates transport cryptography to libcurl and ssh, and signing to gpg, gpgsm and ssh-keygen.
vendor: Git project
website: https://git-scm.com/
purl: pkg:generic/git
---

[Git](https://git-scm.com/) is a distributed version control system. It has no cryptography of its own for transport: HTTPS goes through libcurl and its TLS library, SSH through the system `ssh`, and signing through `gpg`, `gpgsm` or `ssh-keygen`.

So Git is as post-quantum as those programs. For HTTPS, see [curl](/curl/) and [OpenSSL](/openssl/); for SSH, see [OpenSSH](/openssh/). Git itself has no setting for [key exchange groups](https://github.com/git/git/blob/566b6997dd4710b625c0882cf10a7443bf52d183/INSTALL), and documents no [post-quantum signature type](https://github.com/git/git/blob/566b6997dd4710b625c0882cf10a7443bf52d183/Documentation/config/gpg.adoc).

{: .guidance }
> To restrict SSH key exchange, run `git config core.sshCommand "ssh -o KexAlgorithms=mlkem768x25519-sha256,sntrup761x25519-sha512"`; Git has no equivalent for [HTTPS groups](https://github.com/git/git/blob/566b6997dd4710b625c0882cf10a7443bf52d183/Documentation/config/http.adoc).

## What to know

- **HTTPS** groups are set in libcurl or its TLS library, not in Git.
- **SSH** uses whatever `ssh` offers; OpenSSH 10.0 or later uses `mlkem768x25519-sha256` by default.
- **Signing is classical in practice.** `gpg` has no post-quantum signatures, `gpgsm` has ML-DSA signing in its [development branch only](https://github.com/gpg/gnupg/blob/52c687ba11736fe51c461b1e8f9f79370d792365/NEWS), and `ssh-keygen` can make [`mldsa44-ed25519`](/ssh-mldsa44-ed25519/) keys, but neither project documents Git signing with them.

## Proofs

```proof
git-alpine
```
