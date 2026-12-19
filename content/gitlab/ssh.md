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

## Cryptographic operations

GitLab is the [SSH](/ssh/) server; see [GitLab](/gitlab/) for the deployments.

### GitLab.com

- Host keys: ssh-mldsa44-ed25519, ECDSA, Ed25519 and RSA. The [announcement](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) gives the post-quantum key's fingerprint as `SHA256:GPQejtZppT30ZIAkUg/zDhPJ8CDF7Zrn7bBE0EJO+co`. Fingerprints for the classical keys are [in the documentation](https://docs.gitlab.com/user/gitlab_com/).
- OpenSSH "still picks a classical host key" unless `HostKeyAlgorithms` puts the new one first.
- Key exchange: mlkem768x25519-sha256; "OpenSSH 10.0 and later pick `mlkem768x25519-sha256` by default, and GitLab.com supports it". The proof also records classical methods, including `diffie-hellman-group14-sha1`.
- SSH server software: the server identifies itself as `GitLab-SSHD`. A page on group SSH certificates says the feature ["uses the GitLab SSH server instead and doesn't require OpenSSH configuration"](https://docs.gitlab.com/administration/operations/ssh_certificates/).
- Port 443 is available on `altssh.gitlab.com`.

### User keys

| Key type | GitLab.com and self-managed default |
|---|---|
| [Ed25519](/ed25519/), `ed25519-sk`, `ecdsa-sk` | allowed |
| ECDSA | allowed |
| [RSA](/rsa/) | allowed; maximum 8192 bits "due to Go limitations" |
| DSA | forbidden |
| [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) | allowed from [GitLab 19.7](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/); not in FIPS mode |

- GitLab.com "uses the default SSH key restrictions"; a self-managed administrator can restrict [each type and set a minimum length](https://docs.gitlab.com/security/ssh_keys_restrictions/).
- Keys that do not meet a restriction are disabled, not removed.
- ssh-mldsa44-ed25519 is the only post-quantum type. It works for Git over SSH, commit signing and group SSH certificate authorities.
- OpenSSH 10.5 makes keys in an older format, `ssh-mldsa44-ed25519@openssh.com`, and ["GitLab rejects those keys"](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/). The OpenSSH shipped with macOS is too old.

### Self-managed: OpenSSH

- The SSH daemon is the one the operating system provides; GitLab ["does not install or manage OpenSSH"](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab).
- Algorithms are set in `/etc/ssh/sshd_config`, separately from [`gitlab-sshd`](https://docs.gitlab.com/administration/operations/gitlab_sshd/); see [OpenSSH](/openssh/).
- OpenSSH 9.9 or later offers mlkem768x25519-sha256 and sntrup761x25519-sha512.
- ssh-mldsa44-ed25519 user keys need OpenSSH 10.6 or later on the server.

### Self-managed: gitlab-sshd

- `gitlab-sshd` is "a standalone SSH server written in Go", part of the `gitlab-shell` package, and ["a lightweight alternative to OpenSSH"](https://docs.gitlab.com/administration/operations/gitlab_sshd/). It does not read `/etc/ssh/sshd_config`.
- It is built on `golang.org/x/crypto/ssh`; see [Go](/go/). Its defaults are those of the version GitLab Shell is built against.
- GitLab Shell on main ([commit 9799199](https://gitlab.com/gitlab-org/gitlab-shell/-/blob/9799199645416d1790b8a619acd044c27527db28/go.mod), 2026-12-04) requires `golang.org/x/crypto v0.58.0`. That version's default key exchange list is mlkem768x25519-sha256, curve25519-sha256, ecdh-sha2-nistp256, ecdh-sha2-nistp384, ecdh-sha2-nistp521, diffie-hellman-group14-sha256, then a [SHA-1 group](https://github.com/golang/crypto/blob/8fdf07b3114278fb3b78c1cf1814e08bd851eb4c/ssh/common.go#L96-L105).
- Whether FIPS builds offer the hybrid is not documented.
- ssh-mldsa44-ed25519 user keys need `gitlab-sshd` from [GitLab 19.7](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/).
- Host key algorithms are derived from the host keys loaded; an RSA host key makes it offer `rsa-sha2-256`, `rsa-sha2-512` and `ssh-rsa`.

## Versions

| Change | Version | Source |
|---|---|---|
| `gitlab-sshd` offers mlkem768x25519-sha256 | GitLab 18.2.4 or later | [support article](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab) |
| `public_key_algorithms` setting | GitLab 17.2 | [docs](https://docs.gitlab.com/administration/operations/gitlab_sshd/) |
| Default algorithms changed; before 18.3 GitLab Shell had hard-coded lists | GitLab 18.3 and 18.4 | [docs](https://docs.gitlab.com/administration/operations/gitlab_sshd/) |
| Hard-coded lists removed, then restored for non-FIPS builds | GitLab Shell 14.44.0, 14.45.0 | [changelog](https://gitlab.com/gitlab-org/gitlab-shell/-/blob/9799199645416d1790b8a619acd044c27527db28/CHANGELOG) |
| `golang.org/x/crypto` v0.38.0, the first tag with mlkem768x25519-sha256 | GitLab Shell 14.43.0 | [changelog, x/crypto](https://gitlab.com/gitlab-org/gitlab-shell/-/blob/9799199645416d1790b8a619acd044c27527db28/CHANGELOG) |
| `ssh_host_keys_dir` for fingerprints | GitLab 19.7 | [docs](https://docs.gitlab.com/administration/operations/gitlab_sshd/) |
| ssh-mldsa44-ed25519 user keys, all tiers and deployments | GitLab 19.7 | [announcement](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) |
| GitLab.com: ssh-mldsa44-ed25519 host key and user keys | 2026-12-18 | [announcement](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) |

- The mapping from GitLab Shell versions to GitLab versions was not confirmed.

## Configuration

### Enabling

- Client, for GitLab.com: OpenSSH 10.6 or later, an ssh-mldsa44-ed25519 key, and the `~/.ssh/config` block above. Check with `ssh -v -T git@gitlab.com`; the [debug output](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) should show `kex: algorithm: mlkem768x25519-sha256` and `kex: host key algorithm: ssh-mldsa44-ed25519`.
- OpenSSH: use version 9.9 or [later and leave the default `KexAlgorithms`](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab).
- `gitlab-sshd`: upgrade GitLab to 18.2.4 or later.

### Disabling classical algorithms

- `gitlab-sshd` settings, in `gitlab.rb` or Helm values: `kex_algorithms`, `ciphers`, `macs`, `public_key_algorithms` (Helm: `kexAlgorithms`, `macs`, `publicKeyAlgorithms`, `ciphers`). Each [replaces the default list for that type](https://docs.gitlab.com/administration/operations/gitlab_sshd/).
- The documentation's example keeps `curve25519-sha256`, three `ecdh-sha2-*` groups and `diffie-hellman-group16-sha512` beside mlkem768x25519-sha256; it removes SHA-1 algorithms only.
- A name GitLab Shell does not recognise is dropped without error; a mistake in `public_key_algorithms` stops clients authenticating.
- The settings apply only to the port `gitlab-sshd` listens on.
- Host key algorithms cannot be set; exclude the RSA host key with `host_keys_glob` to stop offering `ssh-rsa`.
- GitLab.com keeps classical algorithms; a client can only prefer the post-quantum ones.

## HTTPS

- Nothing published on post-quantum key [agreement or certificates for Git over HTTPS](https://docs.gitlab.com/user/gitlab_com/).
- The GitLab.com settings page describes TLS only for Pages custom domains.

## Vendor commitments

- No plans beyond the 2026-12-18 announcement.
- Issue [568265](https://gitlab.com/gitlab-org/gitlab/-/work_items/568265) asked GitLab to enable the hybrid by default in `gitlab-sshd`; it was filed and closed on 2025-09-05, and the closing reason was not readable.

## Proofs

The proofs below record what the servers offer.

```proof
gitlab-ssh
gitlab-https
```
