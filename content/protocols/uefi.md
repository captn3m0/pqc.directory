---
title: UEFI
description: Which signature algorithms the UEFI specification uses for Secure Boot and firmware updates, and what is proposed for post-quantum signatures.
website: https://uefi.org/
alternate_urls: /edk2, /tianocore
---

UEFI is the firmware interface between a machine's hardware and its operating system. Its Secure Boot databases (`db`, `dbx`, `KEK`, `PK`) hold [RSA](/rsa/) keys, [X.509](/x509/) certificates and hashes; [Secure Boot](/secure-boot/) covers what is deployed on top of it.

No published UEFI version defines [ML-DSA](/ml-dsa/), LMS or XMSS. The UEFI Forum whitepaper [Post-Quantum Cryptography: UEFI Specification Updates](https://uefi.org/sites/default/files/resources/UEFI_PQC_Update_Whitepaper_Final.pdf) proposes ML-DSA for `db`, `dbx` and the authenticated variables. The changes are meant for UEFI 2.12, which [Microsoft says](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/pqc-uefi-secure-boot-requirements-windows-devices) isn't published yet.

{: .target }
> [NSA's CNSA 2.0 FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/1/CSI_CNSA_2.0_FAQ_.PDF) asks software and firmware signers to use CNSA 2.0 algorithms exclusively by 2030.

## What to know

- **`PK` and `KEK`:** Microsoft requires the composite `MLDSA87-ECDSA-P384-SHA512` for the authenticated variables in the draft.
- **EDK II:** [#12753](https://github.com/tianocore/edk2/pull/12753) added ML-DSA to `BaseCryptLib`, merged 2026-07-14. Letting `AuthVariableLib` accept ML-DSA certificates now waits on [#13411](https://github.com/tianocore/edk2/pull/13411), still open, which removes the RSA-only check.
