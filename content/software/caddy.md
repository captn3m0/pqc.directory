---
title: Caddy
icon: caddy
description: Web server and reverse proxy written in Go that takes its TLS from the Go standard library.
vendor: Caddy project
website: https://caddyserver.com/
purl: pkg:golang/github.com/caddyserver/caddy/v2
alternate_urls: /caddyserver
---

[Caddy](https://caddyserver.com/) is a web server and reverse proxy written in [Go](/go/). It takes its TLS from the Go standard library.

The hybrid group [X25519MLKEM768](/x25519mlkem768/) has been the default in [TLS 1.3](/tls-1.3/) for clients connecting to Caddy since [2.10.0](https://github.com/caddyserver/caddy/releases/tag/v2.10.0) (2025-04-18). Upstream connections made by `reverse_proxy` use Go's default when `tls_curves` is unset, which includes X25519MLKEM768 from Go 1.24. Certificates Caddy obtains are classical: `key_type` has no [ML-DSA](/ml-dsa/) value.

{: .guidance }
> To require the hybrid group, set `curves x25519mlkem768` in the `tls` directive and `tls_curves x25519mlkem768` in the `reverse_proxy` transport.

## What to know

- **Setting `curves` replaces the default**, so [include the group](https://caddyserver.com/docs/caddyfile/directives/tls) if you set it:

```
tls {
	curves x25519mlkem768 x25519 secp256r1
}
```

- **Only one post-quantum name.** `curves` doesn't accept [SecP256r1MLKEM768](/secp256r1mlkem768/) or [SecP384r1MLKEM1024](/secp384r1mlkem1024/); there's [an open request](https://github.com/caddyserver/caddy/issues/8496) for them, with pull request 8497 "waiting for review".
- **Unknown `curves` names are configuration errors** from [v2.11.8](https://github.com/caddyserver/caddy/releases/tag/v2.11.8) (2026-11-04).
- **Docker:** the official image downloads the upstream release binary, which is statically built Go, so Alpine's OpenSSL plays no part in its TLS.
