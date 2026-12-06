---
title: libssh
description: C library implementing the SSH protocol on the client and server side.
vendor: libssh project
website: https://www.libssh.org/
purl: pkg:generic/libssh
---

[libssh](https://www.libssh.org/) is a C library that implements the SSH protocol for both clients and servers. It is distinct from [libssh2](/libssh2/).

Hybrid key exchange has been the default since 0.12.0 (2026-02-10). The [CHANGELOG](https://gitlab.com/libssh/libssh-mirror/-/blob/c008a85fc970bd2f1eaab1cb742e48a48532eaeb/CHANGELOG) lists `sntrup761x25519-sha512`, `mlkem768nistp256-sha256`, [`mlkem768x25519-sha256`](/mlkem768x25519-sha256/) and `mlkem1024nistp384-sha384` and says "These are now preferred". The 0.11 series has none of them. Host keys, user keys and certificates are classical.

{: .guidance }
> To restrict to hybrids, call `ssh_options_set(session, SSH_OPTIONS_KEY_EXCHANGE, "mlkem768x25519-sha256,sntrup761x25519-sha512")`; the application must expose this.

## What to know

- **`mlkem1024nistp384-sha384`** is built only with OpenSSL 3.5 or later, or libgcrypt.
- **Servers** use `SSH_BIND_OPTIONS_KEY_EXCHANGE`, and both sides read `KexAlgorithms` from a [configuration file](https://gitlab.com/libssh/libssh-mirror/-/blob/c008a85fc970bd2f1eaab1cb742e48a48532eaeb/src/options.c). A peer offering none of the listed algorithms cannot connect.
- **`known_hosts` lines of type `ssh-mldsa44-ed25519`** make `ssh_session_is_known_server()` report the host unknown, because the type isn't recognised ([issue 378](https://gitlab.com/libssh/libssh-mirror/-/work_items/378), open).
- **Coming next:** `ssh-mldsa44-ed25519` keys are [requested](https://gitlab.com/libssh/libssh-mirror/-/work_items/589), and pure ML-DSA keys are in a [draft merge request](https://gitlab.com/libssh/libssh-mirror/-/merge_requests/902).
