---
title: Azure services
icon: microsoftazure
description: Hybrid ML-KEM TLS in Azure Front Door and App Service, and what Key Vault, Application Gateway and Entra ID document.
vendor: Microsoft
website: https://learn.microsoft.com/en-us/azure/frontdoor/tls-key-exchange-policy
---

[Azure](https://learn.microsoft.com/en-us/azure/frontdoor/tls-key-exchange-policy) is Microsoft's cloud platform.

Two services have hybrid key agreement, on the client-facing connection only. Azure Front Door uses hybrid `X25519MLKEM768` and `SecP256r1MLKEM768` by default in the Standard key exchange policy, announced 2026-11-06. Azure App Service negotiates `X25519MLKEM768` automatically with compatible [TLS 1.3](/tls-1.3/) clients in public Azure, with no [customer setting to enable or require it](https://learn.microsoft.com/en-us/azure/app-service/overview-tls). Key Vault and Managed HSM document no [ML-KEM](/ml-kem/) or [ML-DSA](/ml-dsa/) key type, and [Application Gateway and Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-ssl-policy-overview) document no post-quantum group or signature. Certificates are classical everywhere.

{: .guidance }
> To accept only post-quantum groups on Front Door, choose a Custom key exchange policy; a policy with only [hybrid groups cannot serve TLS 1.2 clients](https://learn.microsoft.com/en-us/azure/frontdoor/tls-key-exchange-policy).

## What to know

- **Front Door policies:** Standard (default) offers `SecP256r1MLKEM768` and `X25519MLKEM768`; Enhanced offers `SecP256r1MLKEM768` as its only hybrid; Custom can also pick `SecP384r1MLKEM1024`. Default Front Door domains always use Standard.
- **Front Door to origin** "uses a separate TLS connection. The domain's key exchange policy doesn't configure this connection."
- **App Service:** "Setting the minimum TLS version to 1.3 doesn't require post-quantum key exchange." Azure Functions on Azure Container [Apps are excluded](https://learn.microsoft.com/en-us/azure/app-service/overview-tls).
- **Key Vault:** the post-quantum offering is AES-KW key wrapping in [Key Vault Premium, in public preview since 2026-08-05](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/azure-key-vault-premium-and-aes-kw-post-quantum-resistant-key-wrapping-in-public/4544358). ML-KEM and ML-DSA in Managed HSM are ["underway"](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/July-2026-SFI-Progress-Report.pdf).

## Proofs

```proof
microsoft-login-https
azure-https
```
