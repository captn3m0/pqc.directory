---
title: GitLab SSH
description: SSH access to Git repositories on GitLab.com and self-managed GitLab.
vendor: GitLab
website: https://docs.gitlab.com/user/ssh/
---

[GitLab](https://docs.gitlab.com/user/ssh/) serves Git over SSH on GitLab.com and on self-managed instances, using either OpenSSH or its own `gitlab-sshd` server.

Since 2026-12-18, GitLab.com [offers post-quantum algorithms for every part of SSH](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/): [mlkem768x25519-sha256](/mlkem768x25519-sha256/) key exchange, an [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) host key, and ssh-mldsa44-ed25519 user keys. Clients need OpenSSH 10.6 or later, and must be configured to prefer the new host key and user key. GitLab 19.7 accepts these user keys on every deployment, but the SSH server must support them: `gitlab-sshd` from 19.7, or OpenSSH 10.6 or later. They are not available in FIPS mode. GitLab has published nothing on post-quantum algorithms for HTTPS.

{: .guidance }
> With OpenSSH 10.6 or later, create a key with `ssh-keygen -t mldsa44-ed25519`, add it to GitLab, and put [this block](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) at the top of `~/.ssh/config`, above any `Host *` block:
>
> ```
> Host gitlab.com
>   IdentityFile ~/.ssh/id_mldsa44_ed25519
>   HostKeyAlgorithms ^ssh-mldsa44-ed25519
>   KexAlgorithms ^mlkem768x25519-sha256
> ```

## What to know

- **GitLab.com host key:** the [announcement](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) gives the ssh-mldsa44-ed25519 key's fingerprint as `SHA256:GPQejtZppT30ZIAkUg/zDhPJ8CDF7Zrn7bBE0EJO+co`. OpenSSH "still picks a classical host key" unless `HostKeyAlgorithms` puts the new one first.
- **Check it works:** `ssh -v -T git@gitlab.com` should show `kex: algorithm: mlkem768x25519-sha256` and `kex: host key algorithm: ssh-mldsa44-ed25519`.
- **OpenSSH 10.5 keys are rejected:** it makes keys in an older format, `ssh-mldsa44-ed25519@openssh.com`, and ["GitLab rejects those keys"](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/). The OpenSSH shipped with macOS is too old.
- **Classical stays on:** GitLab.com keeps classical algorithms; a client can only prefer the post-quantum ones.
- **On self-managed, OpenSSH is yours to upgrade.** GitLab ["does not install or manage OpenSSH"](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab); its algorithms are set in `/etc/ssh/sshd_config`. See [OpenSSH](/openssh/).
- **`gitlab-sshd` settings replace the defaults.** `kex_algorithms`, `ciphers`, `macs` and `public_key_algorithms` each [replace the default list for that type](https://docs.gitlab.com/administration/operations/gitlab_sshd/). A name GitLab Shell does not recognise is dropped without error; a mistake in `public_key_algorithms` stops clients authenticating.

## Which version you have

| SSH server | Hybrid key exchange | ssh-mldsa44-ed25519 user keys |
|---|---|---|
| GitLab.com | {green}yes | {green}yes, since 2026-12-18 |
| `gitlab-sshd` | {green}GitLab 18.2.4 or later | {green}GitLab 19.7 or later |
| OpenSSH | {green}9.9 or later | {green}10.6 or later |

## Proofs

The proofs below record what the servers offer.

```proof
gitlab-ssh
gitlab-https
```
