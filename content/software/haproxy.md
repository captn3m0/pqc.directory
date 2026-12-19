---
title: HAProxy
icon: haproxy
description: Load balancer and reverse proxy that takes its TLS from OpenSSL or a compatible library.
vendor: HAProxy Technologies
website: https://www.haproxy.org/
purl: pkg:generic/haproxy
---

[HAProxy](https://www.haproxy.org/) is a load balancer and reverse proxy. It builds against OpenSSL or a compatible library and only passes that library a group list.

So post-quantum key agreement comes from the library: OpenSSL's default list from 3.5 [puts](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/) the hybrid group [X25519MLKEM768](/x25519mlkem768/) first, and [a maintainer wrote](https://github.com/haproxy/haproxy/issues/3171) that "it's the SSL library that provides PQC". HAProxy's own manual and changelog name [no post-quantum group](https://raw.githubusercontent.com/haproxy/haproxy/master/CHANGELOG). Certificates are classical.

{: .guidance }
> To restrict groups, set `ssl-default-bind-curves` and `ssl-default-server-curves` in `global`; that HAProxy accepts the string `X25519MLKEM768` there was not tested.

## What to know

- **Frontend and backend are separate.** `ssl-default-bind-curves` or bind `curves` sets the frontend; `ssl-default-server-curves` or server `curves` (from the [3.0 manual](https://docs.haproxy.org/3.0/configuration.html)) sets backends.
- **SNI inspection:** frontends that read the ClientHello with `req.ssl_sni` need `tcp-request inspect-delay` plus `tcp-request content accept if { req.ssl_hello_type 1 }`. Without them, larger X25519MLKEM768 ClientHellos failed intermittently ([issue 3148](https://github.com/haproxy/haproxy/issues/3148)).
- **Docker:** the official `haproxy` 3.5 images are built on OpenSSL 3.5.10 ([Dockerfile](https://github.com/docker-library/haproxy/blob/ef446db/3.5/Dockerfile)), so they get OpenSSL's default.
