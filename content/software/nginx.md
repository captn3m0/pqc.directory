---
title: nginx
icon: nginx
description: Web server and reverse proxy that takes its TLS from OpenSSL or a compatible library.
vendor: F5
website: https://nginx.org/
purl: pkg:generic/nginx
---

[nginx](https://nginx.org/) is a web server and reverse proxy that takes its TLS from OpenSSL or a compatible library.

Built against [OpenSSL](/openssl/) 3.5 or later, nginx offers the hybrid group [X25519MLKEM768](/x25519mlkem768/) in [TLS 1.3](/tls-1.3/) by default. With an earlier OpenSSL it is classical. No nginx release added post-quantum support of its own, and the documentation doesn't cover [ML-DSA](/ml-dsa/) certificates.

{: .guidance }
> To offer only the hybrid group, set `ssl_ecdh_curve X25519MLKEM768;`, which stops clients without the group from connecting.

## What to know

- **Check your OpenSSL** with `nginx -V`.
- **A classical-only `ssl_ecdh_curve` overrides the default.** The default, [`auto`](https://nginx.org/en/docs/http/ngx_http_ssl_module.html), uses OpenSSL's list. If your config sets its own list, delete it or add the group:

```
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
```

- **Log the negotiated group** with `$ssl_curve` (1.21.5 and later):

```
log_format tls '$remote_addr $ssl_protocol $ssl_curve';
```

## Which version you have

Hybrid by default assumes the distribution's configuration does not set `ssl_ecdh_curve`.

| Distribution | nginx | OpenSSL | Hybrid by default |
|---|---|---|---|
| Debian 12 (bookworm) | [1.22.1](https://packages.debian.org/bookworm/nginx) | 3.0.22 | {red}no |
| Debian 13 (trixie) | [1.26.3](https://packages.debian.org/trixie/nginx) | 3.5.10 | {green}yes |
| Ubuntu 22.04 (jammy) | [1.18.0](https://packages.ubuntu.com/jammy/nginx) | 3.0.2 | {red}no |
| Ubuntu 24.04 (noble) | [1.24.0](https://packages.ubuntu.com/noble/nginx) | 3.0.13 | {red}no |
| Ubuntu 26.04 (resolute) | [1.28.3](https://packages.ubuntu.com/resolute/nginx) | 3.5.5 | {green}yes |
| Alpine 3.25 | [1.30.8](https://pkgs.alpinelinux.org/packages?name=nginx&branch=v3.25&arch=x86_64) | 3.5.10 | {green}yes |
| Docker `nginx:mainline` | [1.31.10](https://github.com/nginxinc/docker-nginx/blob/d6e8ee84e5fa87b7279a3a25b0b6de7d55c24f3e/mainline/debian/Dockerfile) | from `debian:trixie-slim` | {green}yes |
