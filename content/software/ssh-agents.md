---
title: SSH agents
description: Which key types the widely used SSH agents can hold, and whether any holds a post-quantum or hybrid signature key type.
alternate_urls: /ssh-agent
---

An SSH agent holds a user's private keys and signs for them when a client authenticates. It takes no part in key exchange, which the SSH client and server handle. For key exchange, see [OpenSSH](/openssh/).

OpenSSH added the hybrid key type [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) to its [key type table](https://www.openssh.org/releasenotes.html#10.6) in 10.6. Among the other agents below, only a Win32-OpenSSH preview build defines it, and KeePassXC has an open pull request for it. Secretive holds pure [ML-DSA](/ml-dsa/) keys. None of the other agents below holds a post-quantum key type.

## Agents

| Agent | Post-quantum or hybrid key type |
|---|---|
| [OpenSSH `ssh-agent`](https://man.openbsd.org/ssh-agent.1) | {green}`ssh-mldsa44-ed25519` from 10.6 |
| [Secretive](/secretive/) | {orange}pure `ssh-mldsa-65` and `ssh-mldsa-87` since [3.0.0](https://github.com/maxgoedjen/secretive/releases/tag/v3.0.0), on macOS 26 or later |
| [Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH/releases/tag/10.4.0.0p1-Preview) | {orange}preview: v10.4.0.0 build defines the experimental 10.4 name `ssh-mldsa44-ed25519@openssh.com` |
| [KeePassXC](https://github.com/keepassxreboot/keepassxc/blob/fef511f45c191745b3822e2585de8e050daeada2/src/sshagent/OpenSSHKey.cpp#L551-L571) | {orange}in progress: pull request 13522 is open; 2.8.0 fails with "Unknown key type" |
| [GNOME Keyring / `gcr-ssh-agent`](https://github.com/GNOME/gcr/blob/f54fba95d6590b8d501382fc4edd52965aa3dfec/gcr/gcr-openssh.c#L119-L126) | whatever the installed OpenSSH `ssh-agent` supports, since it starts `ssh-agent -D` |
| [GnuPG `gpg-agent`](https://github.com/gpg/gnupg/blob/52c687ba11736fe51c461b1e8f9f79370d792365/agent/command-ssh.c#L331-L356), see [GnuPG](/gnupg/) | {red}classical |
| [Pageant (PuTTY)](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html) | {red}classical; PuTTY 0.83 added ML-KEM key exchange only |
| [Bitwarden](https://github.com/bitwarden/clients/blob/51b9d34dd2ec973aa33ec74bdf8143edf4698fb2/apps/desktop/desktop_native/ssh_agent/src/agent.rs#L12-L15) | {red}classical: Ed25519, ECDSA and RSA |
| [yubikey-agent](https://github.com/FiloSottile/yubikey-agent/blob/v0.1.6/README.md), see [YubiKey](/yubico/yubikey/) | {red}classical: RSA or ECDSA P-256 |
| [1Password SSH agent](/1password/ssh-agent/) | {red}classical: [Ed25519; RSA 2048, 3072, 4096](https://www.1password.dev/ssh/manage-keys/) |
