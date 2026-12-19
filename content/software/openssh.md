---
title: OpenSSH
icon: openbsd
description: SSH client and server from the OpenBSD project.
vendor: OpenBSD
website: https://www.openssh.com/
purl: pkg:generic/openssh
alternate_urls: /sshd, /ssh-keygen
---

[OpenSSH](https://www.openssh.com/) is the SSH client and server from the OpenBSD project.

Key exchange has been hybrid by default since [9.0](https://www.openssh.org/releasenotes.html#9.0), and uses [mlkem768x25519-sha256](/mlkem768x25519-sha256/) since [10.0](https://www.openssh.org/releasenotes.html#10.0). From [10.6](https://www.openssh.org/releasenotes.html#10.6) you can also use a hybrid signature key, [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/), for host and user keys, and from 10.6p2 for CA signatures. Everything post-quantum in OpenSSH is hybrid.

{: .guidance }
> To allow only hybrid key exchange, set `KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com` in `ssh_config` or `sshd_config`.

## What to know

- **Signature keys aren't automatic.** Generate one with `ssh-keygen -t mldsa44-ed25519`. A server only offers it once it has a host key of that type. Keys made with the experimental 10.4 support [must be regenerated](https://www.openssh.org/releasenotes.html#10.6).
- **Turning classical off** has no single switch. Use the `KexAlgorithms` line above, and on 10.6 or later:

```
HostKeyAlgorithms ssh-mldsa44-ed25519-cert,ssh-mldsa44-ed25519
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519-cert,ssh-mldsa44-ed25519
CASignatureAlgorithms ssh-mldsa44-ed25519
```

  Peers that support none of these can't connect.
- **Warnings:** the client warns since [10.1](https://www.openssh.org/releasenotes.html#10.1) when key exchange isn't post-quantum, and the server logs it since 10.6. `WarnWeakCrypto no-pq-kex` turns that off.
- **8.9 (Ubuntu 22.04)** has the hybrid but doesn't prefer it. Add `KexAlgorithms ^sntrup761x25519-sha512@openssh.com` to `ssh_config`.
- **Coming next:** OpenBSD -current [prefers the hybrid signature](https://marc.info/?l=openbsd-cvs&m=179629067868097&w=2), adds [`ssh-mldsa87-p384`](https://marc.info/?l=openbsd-cvs&m=179643138352662&w=2) and makes `ssh-keygen` [generate P-384 keys by default](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8). None of it is in a release yet.

SSH agents hold user keys and are covered on [SSH agents](/ssh-agents/).

## Which version you have

Run `ssh -V`.

| Distribution | OpenSSH | Hybrid key exchange | `ssh-mldsa44-ed25519` |
|---|---|---|---|
| Debian 12 (bookworm) | [9.2p1](https://packages.debian.org/bookworm/openssh-client) | {green}default, sntrup761 | {red}no |
| Debian 13 (trixie) | [10.0p1](https://packages.debian.org/trixie/openssh-client) | {green}default, mlkem768 | {red}no |
| Ubuntu 22.04 (jammy) | [8.9p1](https://packages.ubuntu.com/jammy/openssh-client) | {orange}listed, not preferred | {red}no |
| Ubuntu 24.04 (noble) | [9.6p1](https://packages.ubuntu.com/noble/openssh-client) | {green}default, sntrup761 | {red}no |
| Ubuntu 26.04 (resolute) | [10.2p1](https://packages.ubuntu.com/resolute/openssh-client) | {green}default, mlkem768 | {red}no |
| Alpine 3.25 | [10.6p2](https://pkgs.alpinelinux.org/packages?name=openssh&branch=v3.25&arch=x86_64) | {green}default, mlkem768 | {green}yes |
