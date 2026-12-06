---
title: Microsoft
icon: microsoft
description: Windows, Azure and .NET post-quantum support, and Microsoft's Quantum Safe Program target of 2029.
vendor: Microsoft
website: https://learn.microsoft.com/en-us/security/saf/foundations/post-quantum-cryptography-readiness
---

[Microsoft's post-quantum readiness guidance](https://learn.microsoft.com/en-us/security/saf/foundations/post-quantum-cryptography-readiness) covers its operating system, developer platform and cloud, which are Windows, .NET and Azure.

Windows Schannel has hybrid [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/), but [they are not enabled by default](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later). Azure Front Door does use hybrid groups by default for client connections. [ML-DSA](/ml-dsa/) is available in [Windows CNG and .NET 10](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-apis-now-generally-available-on-microsoft-platforms/4469093).

{: .target }
> 2029: Microsoft's goal "is to transition products and services to PQC by 2029".

## Map

| Area | Key agreement | Signature | Page |
|---|---|---|---|
| Windows Schannel TLS | hybrid and pure ML-KEM groups, available | {green}ML-DSA authentication, available from the 2026-10 update | [Windows](/microsoft/windows/) |
| Windows CNG, AD CS, SymCrypt | {green}ML-KEM-512/768/1024 | {green}ML-DSA-44/65/87 | [Windows](/microsoft/windows/) |
| Azure Front Door, App Service | hybrid, default | classical certificates | [Azure](/microsoft/azure/) |
| Key Vault | no ML-KEM key type documented | no ML-DSA key type documented | [Azure](/microsoft/azure/) |
| .NET 10 | {green}`MLKem` class | {green}`MLDsa`, `SlhDsa` classes | [.NET](/microsoft/dotnet/) |
| Azure DevOps SSH | none documented | {grey}see page | [Azure DevOps SSH](/microsoft/azure-devops/) |
