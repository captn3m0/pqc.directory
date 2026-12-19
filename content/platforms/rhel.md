---
title: Red Hat Enterprise Linux and derivatives
icon: redhat
description: Library versions, crypto-policies subpolicies and FIPS behaviour for post-quantum algorithms on RHEL, CentOS Stream, AlmaLinux and Rocky Linux.
vendor: Red Hat
website: https://www.redhat.com/
alternate_urls: /redhat, /red-hat, /almalinux, /rocky, /rocky-linux, /centos
---

[Red Hat Enterprise Linux](https://www.redhat.com/) (RHEL) is the commercial Linux distribution from Red Hat. CentOS Stream, AlmaLinux and Rocky Linux follow it, and all of them pick algorithms system-wide through `crypto-policies`.

Hybrid key exchange is the default from [RHEL 10.1](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/whats_new-rhel_10_1_new_features_and_enhancements_security), along with pure [ML-DSA](/ml-dsa/) signatures, in every policy including `FIPS`. On [RHEL 9.7 and later](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/9.7_release_notes/new-features) you have to turn them on. RHEL 8 and 7 have nothing post-quantum.

{: .guidance }
> On RHEL 9.7 and later run `update-crypto-policies --set DEFAULT:PQ` to turn them on; on RHEL 10.1 and later run `update-crypto-policies --set DEFAULT:NO-PQ` to turn them off.

## Which release you need

| Release | Hybrid key exchange | OpenSSL |
|---|---|---|
| RHEL 10.1 and later | {green}default | 3.5 |
| RHEL 10.0 | {orange}Technology Preview, `TEST-PQ` from [`crypto-policies-pq-preview`](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/whats_new-rhel_10_0_technology_preview_features_security) | not stated |
| RHEL 9.7 and later | {orange}available with the `PQ` subpolicy; SSH from [9.8](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/9.8_release_notes/new-features) | 3.5 |
| RHEL 8.10 | {red}no | [1.1.1k](https://repo.almalinux.org/almalinux/8/BaseOS/x86_64/os/Packages/) |
| RHEL 7.9 | {red}no | [1.0.2k](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/) |

AlmaLinux, Rocky Linux and CentOS Stream follow the same major versions.

## What to know

- **The policy decides, not the library.** Upstream OpenSSL and OpenSSH defaults don't apply on RHEL.
- **You can't drop only classical.** No subpolicy removes classical groups and keeps the hybrids.
- **FIPS:** from [10.2](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/whats_new-rhel_10_2_new_features_and_enhancements_security), OpenSSH has `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384`, which work in FIPS mode. Upstream OpenSSH doesn't have these.
- **Keys from 10.0:** `oqsprovider` used a pre-standard key format, so ML-KEM and ML-DSA keys made on 10.0 [need converting](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/whats_new-rhel_10_1_new_features_and_enhancements_security).
