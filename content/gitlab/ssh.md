---
title: GitLab SSH
description: SSH access to Git repositories on GitLab.com and self-managed GitLab.
vendor: GitLab
website: https://docs.gitlab.com/user/ssh/
---

[GitLab](https://docs.gitlab.com/user/ssh/) serves Git over SSH on GitLab.com and on self-managed instances, using either OpenSSH or its own `gitlab-sshd` server.

For GitLab.com, GitLab hasn't published a key exchange list or a post-quantum statement; the proofs below show what the server offers. On self-managed instances it depends on the SSH server: OpenSSH 9.9 or later offers [mlkem768x25519-sha256](/mlkem768x25519-sha256/) and [sntrup761x25519-sha512](/sntrup761x25519-sha512/), and `gitlab-sshd` offers mlkem768x25519-sha256 from GitLab 18.2.4. Host keys and user keys are classical everywhere, with no [post-quantum key type documented](https://docs.gitlab.com/user/gitlab_com/).

{: .guidance }
> On a Linux package install with `gitlab-sshd`, set `gitlab_sshd['kex_algorithms']` in `/etc/gitlab/gitlab.rb` and run `gitlab-ctl reconfigure`.

## What to know

- **OpenSSH is yours to upgrade.** [GitLab does not install or manage OpenSSH](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab); its algorithms are set in `/etc/ssh/sshd_config`, separately from `gitlab-sshd`. See [OpenSSH](/openssh/).
- **`gitlab-sshd` settings replace the defaults.** `kex_algorithms`, `ciphers`, `macs` and `public_key_algorithms` (Helm: `kexAlgorithms`, `macs`, `publicKeyAlgorithms`, `ciphers`) each [replace the default list for that type](https://docs.gitlab.com/administration/operations/gitlab_sshd/). A name GitLab Shell does not recognise is dropped without error; a mistake in `public_key_algorithms` stops clients authenticating.
- **The documented example keeps classical groups** beside mlkem768x25519-sha256; it removes SHA-1 algorithms only.
- **GitLab.com** has no setting for any of this.

## Proofs

```proof
gitlab-ssh
gitlab-https
```
