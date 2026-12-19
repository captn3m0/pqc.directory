---
title: PostgreSQL
icon: postgresql
description: Relational database server whose client connections use TLS from OpenSSL.
vendor: PostgreSQL Global Development Group
website: https://www.postgresql.org/
purl: pkg:generic/postgresql
alternate_urls: /postgres, /pgsql
---

[PostgreSQL](https://www.postgresql.org/) is a relational database server. Client connections to it use TLS from OpenSSL.

Key agreement is classical unless configured. In 18 and 19 the server setting [`ssl_groups`](https://www.postgresql.org/docs/18/release-18.html) (`ssl_ecdh_curve` before 18) defaults to `X25519:prime256v1`, which is [X25519](/x25519/) and NIST P-256 and has no hybrid group. The `libpq` client has no option for [key agreement groups](https://www.postgresql.org/docs/18/libpq-connect.html).

## Mitigation

On a build linked to [OpenSSL](/openssl/) 3.5 or later you can try adding [`X25519MLKEM768`](/x25519mlkem768/) to `ssl_groups`, though PostgreSQL does not document that it is accepted there. Otherwise you can reach the server through a tunnel with a hybrid handshake, such as [Tailscale](/tailscale/).
