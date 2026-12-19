---
title: Gitea and Forgejo
icon: gitea
description: Self-hosted Git forges whose built-in SSH server uses golang.org/x/crypto/ssh, and the settings for its key exchange.
vendor: Gitea and Forgejo projects
website: https://forgejo.org/
alternate_urls: /forgejo
---

[Gitea](https://github.com/go-gitea/gitea) and [Forgejo](https://forgejo.org/) are self-hosted Git forges. Both can serve Git over SSH with a built-in Go server (`START_SSH_SERVER`, default `false`) or through the system SSH daemon, and the algorithm settings apply to the [built-in server only](https://docs.gitea.com/administration/config-cheat-sheet). With the system daemon, see [OpenSSH](/openssh/).

Forgejo has put the hybrid [mlkem768x25519-sha256](/mlkem768x25519-sha256/) first in its default key exchange [list since v12.0.0](https://codeberg.org/forgejo/forgejo/src/commit/308810cdd17e3edf928d38c5d410acf2c7aa7618/modules/setting/ssh.go). Gitea's built-in server has used the [Go](/go/) library defaults since 1.25.0, and their first entry is mlkem768x25519-sha256, though the configuration cheat sheet still lists a [default without](https://github.com/go-gitea/gitea/blob/cf644d565d09d1592526919f7eabbb683f5d83ae/go.mod) it. Host keys are classical.

{: .guidance }
> To choose key exchange algorithms for the built-in server, set `SSH_SERVER_KEY_EXCHANGES` in the `[server]` section of [`app.ini`](https://forgejo.org/docs/latest/admin/config-cheat-sheet/).

## What to know

- **Turning classical off:** list only the wanted algorithms in `SSH_SERVER_KEY_EXCHANGES`; clients that offer none of them cannot connect.
- **Post-quantum user keys** (`ssh-mldsa44-ed25519`) aren't accepted by any release. Gitea has [merged the change](https://github.com/go-gitea/gitea/pull/40660) for the unreleased 29.0.0; installs that restrict key types will need `MLDSA44-ED25519 = -1` under `[ssh.minimum_key_sizes]` to keep it disabled. Forgejo's pull request 15521 is open ([issue 14049](https://codeberg.org/forgejo/forgejo/issues/14049)).

## Proofs

```proof
gitea-ssh
```
