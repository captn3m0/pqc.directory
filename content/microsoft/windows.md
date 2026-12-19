---
title: Windows and SymCrypt
icon: windows
description: SymCrypt, CNG, Schannel TLS hybrid key agreement and Active Directory Certificate Services in Windows 11 and Windows Server 2025.
vendor: Microsoft
website: https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later
purl: pkg:github/microsoft/symcrypt
alternate_urls: /schannel, /symcrypt
---

[Windows](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later) provides TLS to applications through Schannel and cryptographic primitives through CNG and SymCrypt, and issues certificates through Active Directory Certificate Services (AD CS).

Schannel offers hybrid [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/) for [TLS 1.3](/tls-1.3/), [available but not default](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later). The 2026-10 update added pure `MLKEM768` and `MLKEM1024` groups and ML-DSA TLS authentication. CNG and SymCrypt have had [ML-KEM](/ml-kem/) and [ML-DSA](/ml-dsa/) since 2025-11, and AD CS has issued ML-DSA certificates on new CAs since 2026-05.

{: .guidance }
> Run `Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0` from an elevated [PowerShell prompt to enable hybrid key agreement](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389).

## What to know

- **One list for the whole system.** The group order "affects all services on the system", including [Remote Desktop and Kestrel](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/remote-desktop-protocol-and-pqc-tls-1-3-hybrid/4562178). No service restart is needed. Group Policy "ECC Curve Order" or MDM can set it instead, and ["Group Policy will override this setting"](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later).
- **Dropping classical groups** is possible by removing them from that list: "You could drop the bottom three, but you may get regressions until more services adopt PQC". Clients without TLS 1.3 and ML-KEM then cannot connect.
- **TLS 1.2 and earlier** "do not and will not support post-quantum key establishment."
- **Browsers don't use Schannel.** Microsoft Edge 131 and later has hybrid key agreement by default from its own stack, while PowerShell on a default Windows 11 install negotiated `X25519` ([2026-12-04](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/browsers-and-post-quantum-cryptography/4579454)).
- **AD CS needs a new CA:** "PQC support requires newly deployed CAs (as existing CAs cannot be upgraded in place)". ML-KEM and composite certificates are ["Planned"](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370).

## Which version you have

| Change | Date | Update |
|---|---|---|
| ML-KEM and ML-DSA in CNG | 2025-11 | Windows Server 2025, Windows 11 24H2 and 25H2 |
| ML-DSA in AD CS | 2026-05 | KB5087539 |
| Hybrid TLS groups in Schannel | 2026-07-14 | Windows 11 24H2 and 25H2 KB5089573, 26H1 KB5095091, Server 2025 KB5099536 (build 26100.33158) |
| Pure ML-KEM and ML-DSA in TLS | 2026-10 update | Windows 11 24H2 and later, Server 2025 |
