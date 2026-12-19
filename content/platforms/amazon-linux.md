---
title: Amazon Linux
icon: amazonaws
description: Which OpenSSL, OpenSSH, GnuTLS and NSS versions Amazon Linux 2023 and the 2027 preview ship.
vendor: Amazon Web Services
website: https://aws.amazon.com/linux/
alternate_urls: /al2023, /al2, /amazonlinux
---

[Amazon Linux](https://aws.amazon.com/linux/) is the Linux distribution from Amazon Web Services for use on its cloud.

Amazon Linux 2023 and the 2027 preview have hybrid key exchange by default for both TLS and SSH. They ship [OpenSSL 3.5.8](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20261204.md), so [X25519MLKEM768](/x25519mlkem768/) is the default for TLS 1.3, and [OpenSSH 9.9p1](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20261102.md), so the default SSH hybrid is `sntrup761x25519-sha512`. Amazon Linux 2 has neither and reached [end of support](https://aws.amazon.com/amazon-linux-2/faqs/) on 2026-06-30.

## What to know

- **`mlkem768x25519-sha256` needs configuration** in OpenSSH 9.9p1; it is available but not the default.
- **`crypto-policies` is installed** ([20260224 on 2023](https://docs.aws.amazon.com/linux/al2023/release-notes/all-packages-AL2023.12.md), [20260811 on 2027](https://docs.aws.amazon.com/linux/al2027/release-notes/relnotes-2027.0.20261204.md)), but AWS doesn't document whether it ships `NO-PQ` or `TEST-PQ` subpolicies (see [Fedora](/fedora/)).

## Which version you have

| Release | OpenSSL | OpenSSH | Hybrid TLS key agreement | Hybrid SSH key exchange |
|---|---|---|---|---|
| Amazon Linux 2027, preview 2027.0.20261204 | [3.5.8](https://docs.aws.amazon.com/linux/al2027/release-notes/relnotes-2027.0.20261204.md) | 9.9p1 | {green}default | {green}default (sntrup761x25519-sha512) |
| Amazon Linux 2023, 2023.12 | [3.5.8](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20261204.md) | [9.9p1](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20261102.md) | {green}default | {green}default (sntrup761x25519-sha512) |
| Amazon Linux 2 (end of life) | [1.0.2k](https://cdn.amazonlinux.com/2/core/2.0/x86_64/f4d5d3fa589029d813f7e80c57fa6f042e137ea7c85031ae4b9539dfcfdf84ee/repodata/primary.xml.gz) | [7.4p1](https://cdn.amazonlinux.com/2/core/2.0/x86_64/f4d5d3fa589029d813f7e80c57fa6f042e137ea7c85031ae4b9539dfcfdf84ee/repodata/primary.xml.gz) | {red}no | {red}no |
