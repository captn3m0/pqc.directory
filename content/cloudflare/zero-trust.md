---
title: Cloudflare One
description: The device client, Gateway, Access tokens and the SSH proxy in Cloudflare's Zero Trust platform.
vendor: Cloudflare
website: https://developers.cloudflare.com/cloudflare-one/
---

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/) is Cloudflare's zero trust service, made of a device client, a secure web gateway, an SSH proxy and an access service that issues tokens.

The device client uses hybrid [X25519MLKEM768](/x25519mlkem768/) by default on the MASQUE tunnel protocol, which is itself the default. The Gateway uses hybrid key agreement towards a [third-party site when that site supports it](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tls-decryption/#post-quantum-support). The SSH proxy uses hybrid [mlkem768x25519-sha256](/mlkem768x25519-sha256/) by default, with [classical host keys and short-lived certificates](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-infrastructure-access/). Authentication is classical throughout: [Access tokens are signed with RS256](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/).

{: .guidance }
> Set the MDM parameter `enable_post_quantum` to `true` to enable post-quantum key agreement for all traffic through the tunnel; [`false` disables it](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/mdm-deployment/parameters/).

## What to know

- **WireGuard has none.** WireGuard is still selectable, but post-quantum cryptography ["requires the MASQUE protocol"](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).
- **Client versions:** hybrid key agreement over MASQUE needs desktop 2025.5.893.0, iOS 1.11 or Android 2.4.2 ([announcement](https://blog.cloudflare.com/post-quantum-warp/)).
- **Gateway FIPS mode** "requires TLS version 1.2"; its key agreement is not stated.
- **Coming next:** 2027 Q2 for ["post-quantum JWT tokens and post-quantum encrypted and authenticated TLS and SSH."](https://blog.cloudflare.com/project-quantum-leap/)
