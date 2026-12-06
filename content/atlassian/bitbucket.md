---
title: Bitbucket
icon: bitbucket
description: SSH and HTTPS access to Git repositories on Bitbucket Cloud and Bitbucket Data Center.
vendor: Atlassian
website: https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/
---

[Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/) is Atlassian's Git hosting service, offered as Bitbucket Cloud and as the self-managed Bitbucket Data Center, with SSH and HTTPS access.

Bitbucket Cloud SSH has offered the hybrid [mlkem768x25519-sha256](/mlkem768x25519-sha256/) key exchange since 2026-07-06 ([BCLOUD-23914](https://jira.atlassian.com/browse/BCLOUD-23914)). SSH host and user keys are [all classical](https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/). Data Center runs its own SSH server, with no [post-quantum algorithm documented](https://confluence.atlassian.com/bitbucketserver/bitbucket-data-center-and-server-configuration-properties-776640155.html). For HTTPS, Atlassian has [published nothing on post-quantum algorithms](https://support.atlassian.com/security-and-access-policies/docs/supported-security-protocols-for-atlassian-cloud-products/).

{: .target }
> 2026-12-10: SSH access through the `bitbucket.org` hostname is removed; use `ssh.bitbucket.org`.

## What to know

- **Cloud has no setting.** Your client must offer mlkem768x25519-sha256; check with `ssh -Q kex` (see [OpenSSH](/openssh/)). Customers can't disable the classical algorithms.
- **Keys:** host keys are ECDSA ([P-256](/ecdsa-p256/)), [Ed25519](/ed25519/) and [RSA](/rsa/) 2048 bits, the [same on the new hostname](https://community.atlassian.com/forums/Bitbucket-articles/Upcoming-change-to-Bitbucket-Cloud-SSH-access-move-from/ba-p/3234032). User keys can be Ed25519, ECDSA, RSA or DSA; no post-quantum user key such as [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) is documented.
- **Data Center:** an administrator can disable key exchange algorithms with `plugin.ssh.disabled.key.exchanges` in `bitbucket.properties`. Overriding a property does not append the defaults; they "should be included explicitly".

## Proofs

```proof
bitbucket-ssh
bitbucket-https
```
