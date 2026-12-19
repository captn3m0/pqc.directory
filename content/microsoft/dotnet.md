---
title: .NET
icon: dotnet
description: ML-KEM, ML-DSA, SLH-DSA and composite ML-DSA classes in .NET 10, and how TLS behaves through the operating system.
vendor: Microsoft
website: https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries
purl: pkg:github/dotnet/runtime
alternate_urls: /.net, /net
---

[.NET](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries) is Microsoft's cross-platform framework for building applications, and its libraries include the cryptography classes.

.NET 10 (2025-11) has [ML-KEM](/ml-kem/) (`MLKem`), [ML-DSA](/ml-dsa/) (`MLDsa`), [SLH-DSA](/slh-dsa/) (`SlhDsa`) and composite ML-DSA (`CompositeMLDsa`). They depend on the OS, which needs OpenSSL 3.5 or newer or Windows CNG with PQC support, so check `IsSupported`. There's no [hybrid TLS API](https://devblogs.microsoft.com/dotnet/post-quantum-cryptography-in-dotnet/): TLS key agreement is left to the OS stack (`SslStream`, Kestrel), and on Windows Schannel the [hybrid groups are available but not default](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/asp-net-kestrel-and-schannel-ga-with-tls-1-3-post-quantum-cryptography/4536649).

{: .guidance }
> Enable TLS hybrid groups in the OS, on Windows with `Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0`; disabling classical groups is also an OS setting, not .NET code.

## What to know

- **Experimental:** SLH-DSA and composite ML-DSA are marked `[Experimental]` ([diagnostic `SYSLIB5006`](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries)).
- **Certificates:** the classes plug into `CertificateRequest`, `SignedCms` and COSE signing. ML-DSA certificates work with `SslStream` on TLS 1.3 when the OS and peer support them. ML-KEM certificates can't be used for TLS.
- **Your OS decides TLS.** On Windows see [Windows](/microsoft/windows/); on Linux you need system OpenSSL 3.5 or newer, see [OpenSSL](/openssl/).
- **.NET Standard 2.0:** reference a 10.0 version of `Microsoft.Bcl.Cryptography`.
