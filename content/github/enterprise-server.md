---
title: GitHub Enterprise Server
description: Self-hosted GitHub, released in numbered versions.
vendor: GitHub
website: https://docs.github.com/en/enterprise-server@latest
purl: pkg:generic/github-enterprise-server
---

[GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest) is the version of GitHub that a customer installs and runs on its own infrastructure, with its own SSH and HTTPS interfaces.

Hybrid [mlkem768x25519-sha256](/mlkem768x25519-sha256/) key exchange for SSH is planned for version 3.24, which isn't [released yet](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/). [sntrup761x25519-sha512](/sntrup761x25519-sha512/) was announced for version 3.19, but the [3.19 release notes don't mention it](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/). SSH host and user authentication are classical, and GitHub hasn't published anything about post-quantum key agreement for the HTTPS interface.

{: .guidance }
> Restrict SSH key exchange with `ghe-config github-ssl.ssh-kex-algorithms 'kex1,kex2'`, [after `ghe-crypto check`](https://docs.github.com/en/enterprise-server@3.22/admin/configuring-settings/hardening-security-for-your-enterprise/configuring-tls-and-ssh-ciphers).

## What to know

- **Check what your server offers** with `ghe-crypto list ssh-kex-algorithms`; the default list is unpublished.
- **Turning classical off:** from 3.19 an administrator can set the SSH key exchange list, which is how [classical SSH key exchange can be disabled](https://docs.github.com/en/enterprise-server@3.22/admin/configuring-settings/hardening-security-for-your-enterprise/configuring-tls-and-ssh-ciphers). "Overly restrictive cipher suites may prevent clients from connecting".

```
ghe-crypto check ssh-kex-algorithms kex1,kex2
ghe-config github-ssl.ssh-kex-algorithms 'kex1,kex2'
ghe-config-check
ghe-config-apply
```

- **HTTPS** has no setting for key agreement groups.

## Which version you have

| Version | Change | State |
|---|---|---|
| 3.19 | SSH and TLS algorithm lists configurable | {green}[released](https://github.blog/changelog/2025-12-10-github-enterprise-server-3-19-is-now-generally-available) |
| 3.24 | mlkem768x25519-sha256 key exchange | planned |
| 3.25 | SHA-1 `ssh-rsa` and `diffie-hellman-group-exchange-sha256` removed; new RSA keys must be 3072 bits or more | planned |
