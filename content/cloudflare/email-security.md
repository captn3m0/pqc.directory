---
title: Cloudflare Email Security
description: SMTP connections made and received by Cloudflare Email Security in MX deployments.
vendor: Cloudflare
website: https://developers.cloudflare.com/cloudflare-one/email-security/
---

[Cloudflare Email Security](https://developers.cloudflare.com/cloudflare-one/email-security/) filters inbound and outbound mail for phishing and other threats, and connects to other mail servers over SMTP.

Since 2026-08-17 it uses hybrid [X25519MLKEM768](/x25519mlkem768/) key agreement by default on inbound and outbound SMTP connections when the other mail server supports it, in all packages: Advantage, Enterprise, and [Enterprise + PhishGuard](https://developers.cloudflare.com/changelog/post/2026-08-17-post-quantum-key-exchange-mx/). There's nothing to turn on, and classical key agreement cannot be disabled: peers without support "continue to connect with classical key exchange". Authentication is classical, and Cloudflare lists signatures as ["Not yet"](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).

{: .target }
> All Cloudflare products are to be "fully post-quantum" in 2027; [nothing specific to Email Security](https://blog.cloudflare.com/project-quantum-leap/).
