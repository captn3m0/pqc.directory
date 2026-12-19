---
title: Minisign
description: File signing tool; new keys use SLH-DSA-SHA2-128s since 2.0.0, with Ed25519 kept for older verifiers.
vendor: Frank Denis
website: https://jedisct1.github.io/minisign/
purl: pkg:github/jedisct1/minisign
alternate_urls: /minisign2
---

[Minisign](https://jedisct1.github.io/minisign/) signs files and verifies the signatures, mostly for software releases. It only signs, so there is no key agreement to migrate.

[Minisign 2.0.0](https://github.com/jedisct1/minisign/releases/tag/2.0.0) (2026-12-05) makes pure [SLH-DSA](/slh-dsa/) the default for new key pairs, using the [`SLH-DSA-SHA2-128s`](https://github.com/jedisct1/minisign/blob/master/src/slh-dsa.h) parameter set. Version 0.12 and earlier sign with [Ed25519](/ed25519/) only. Existing Ed25519 keys and signatures keep working, and nothing combines the two algorithms in one signature.

{: .guidance }
> Run `minisign -G` with 2.0.0 to create an SLH-DSA key pair; [`minisign -G -E`](https://github.com/jedisct1/minisign/releases/tag/2.0.0) still creates an Ed25519 one.

## What to know

- **Older verifiers can't check the new signatures.** 0.12 and earlier don't verify SLH-DSA. Until the people verifying your files have upgraded, publish both: Minisign's own releases are "signed with both kinds of keys".
- **New file names:** SLH-DSA keys are `minisign2.pub` and `minisign2.key`, and signatures are `<file>.minisig2`.
- **Bigger signatures:** 7,856 bytes instead of 64. The public key stays 32 bytes.
- **Other implementations:** [Minizign](https://github.com/jedisct1/zig-minisign) (Zig) supports SLH-DSA, and [go-minisign](https://github.com/jedisct1/go-minisign) since v0.3.0. The author [says](https://00f.net/2026/12/04/minisign2/) others "will follow".
