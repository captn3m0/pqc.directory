---
title: Cloudflare Tunnel
description: The cloudflared connector and its connection to Cloudflare's network.
vendor: Cloudflare
website: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
purl: pkg:github/cloudflare/cloudflared
---

[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) connects a server to Cloudflare through an outbound connection made by the `cloudflared` program, so the server needs no public address.

`quic` is the default protocol, and on it hybrid [X25519MLKEM768](/x25519mlkem768/) key agreement is the default, with [fallback to classical if the connection fails](https://github.com/cloudflare/cloudflared/blob/60656a9c731ec9e4e74de1f93ff32c826cde05d4/crypto/curves.go). A tunnel forced to `http2` uses classical key agreement. Authentication is classical; Cloudflare lists signatures for Tunnel as ["Not yet"](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-cloudflare-products/).

{: .guidance }
> Run `cloudflared tunnel run --post-quantum <UUID or NAME>` (or set `TUNNEL_POST_QUANTUM`) so `quic` connections use only post-quantum key agreement.

## What to know

- **`--post-quantum` means no fallback.** It allows only [post-quantum key agreement](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/cloudflared-parameters/run-parameters/#post-quantum) and isn't supported with `http2`. In a config file: [`post-quantum: true`](https://blog.cloudflare.com/post-quantum-tunnel/).
- **Origin settings don't apply.** Automatic key exchange and Authenticated Origin Pulls don't work with Tunnel, so [Origin connections](/cloudflare/origin-connections/) [does not apply](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/).
- **Coming next:** post-quantum authentication for Tunnel "soon"; 2027 Q2 for post-quantum authenticated TLS and SSH on internal and customer-facing interfaces ([2026-12-03](https://blog.cloudflare.com/project-quantum-leap/)).
