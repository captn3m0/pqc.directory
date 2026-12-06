---
title: Apache HTTP Server
icon: apache
description: Web server whose mod_ssl module takes its TLS from OpenSSL.
vendor: Apache Software Foundation
website: https://httpd.apache.org/
purl: pkg:generic/apache-httpd
alternate_urls: /apache, /httpd, /apache2
---

The [Apache HTTP Server](https://httpd.apache.org/) is a web server. Its `mod_ssl` module handles HTTPS using OpenSSL, so its post-quantum behaviour follows the OpenSSL it's built against.

Built against OpenSSL 3.5 or later, httpd offers the hybrid group [X25519MLKEM768](/x25519mlkem768/) in [TLS 1.3](/tls-1.3/) by default, with nothing to configure. With an earlier OpenSSL, key [agreement is classical](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html). Certificates and signatures are classical.

{: .guidance }
> To require the hybrid group on the frontend, set `SSLOpenSSLConfCmd Groups X25519MLKEM768`; clients that do not offer it cannot handshake.

## What to know

- **Groups are set through OpenSSL.** `mod_ssl` has no directive of its own; `SSLOpenSSLConfCmd Groups` (httpd 2.4.8 and later) passes the list to OpenSSL, per server or virtual host.
- **Backends can't be changed.** Connections through `mod_proxy` have no documented group setting, and the source applies `SSLOpenSSLConfCmd` to the [server context only](https://github.com/apache/httpd/blob/2.4.71/modules/ssl/ssl_engine_init.c), so OpenSSL's default applies.
- **Docker:** the official `httpd:2.4` and `httpd:2.4-alpine` images are 2.4.71 built on OpenSSL 3.5.10 ([Dockerfile](https://github.com/docker-library/httpd/blob/c8c8e38b8713ac17c11fc183f51f63064062a4da/2.4/Dockerfile)), so they offer the hybrid by default.
