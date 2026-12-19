---
title: Secure Boot
description: What signs the boot chain on Windows and Linux machines today, and which parts have post-quantum signatures.
alternate_urls: /secureboot
---

Secure Boot makes the firmware run only boot code signed by a certificate in its `db` variable. Microsoft signs the Windows boot manager and, for Linux, the shim loader, and the distribution takes over from the shim. The signatures are [RSA](/rsa/); the [UEFI](/uefi/) page covers the specification.

Nothing in the shipped boot chain is post-quantum yet. Microsoft plans composite ML-DSA signatures: [Windows 27H2](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/pqc-uefi-secure-boot-requirements-windows-devices) makes support optional for hardware makers and the 2028 release cycle is the target for making it the default. The Linux kernel can verify [ML-DSA](/ml-dsa/) module signatures, but the shim has no ML-DSA support.

## What to know

- **The 2011 Microsoft certificates have expired** (the last on 2026-10-19, per [Microsoft's notice](https://support.microsoft.com/help/5062710)). Firmware does not check expiry, so [existing signed binaries keep booting](https://www.redhat.com/en/blog/expiration-secure-boot-signing-certificates-2026); what stops is signing and updates with the old keys. Check what a machine trusts with `mokutil --db | grep "Subject:.*Microsoft"`, as in [Debian's guide](https://wiki.debian.org/SecureBoot/CAChanges).

## Components

| Component | Signature algorithm today | Post-quantum status |
|---|---|---|
| shim | RSA, Microsoft UEFI CA | {red}none: the maintainer said in 2025-03 that [it is far off](https://lists.einval.com/pipermail/efi/2025-March/000118.html) |
| Linux kernel modules | RSA, ECDSA P-384, ML-DSA | {green}supported since [7.0](https://docs.kernel.org/7.0/admin-guide/module-signing.html): ML-DSA-44, -65, -87 |
| Android Verified Boot | not stated | {orange}planned: [Android 17](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/) integrates ML-DSA |
| HPE iLO on Gen12 servers | LMS | {green}supported: [LMS](https://www.techzine.eu/blogs/security/142674/hpe-ilo-security-from-remote-management-to-quantum-safe-security/) for boot, ML-DSA afterwards |
