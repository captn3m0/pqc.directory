---
title: Envoy
icon: envoyproxy
description: Proxy and service mesh data plane that takes its TLS from BoringSSL.
vendor: Envoy project
website: https://www.envoyproxy.io/
purl: pkg:github/envoyproxy/envoy
---

[Envoy](https://www.envoyproxy.io/) is a proxy and service mesh data plane. It takes its TLS from [BoringSSL](/boringssl/).

Since 1.40.0 (2026-10-13), Envoy offers the hybrid group [X25519MLKEM768](/x25519mlkem768/) in its default [TLS 1.3](/tls-1.3/) list for downstream and upstream connections, [including FIPS builds](https://github.com/envoyproxy/envoy/blob/1756f7ddc57c66c79884b070ecede100643e78d8/changelogs/1.40.0.yaml#L1625-L1628). Before that the default was classical. Peers that don't support it fall back to X25519 or P-256.

{: .guidance }
> To require the hybrid group, set `ecdh_curves` to `X25519MLKEM768` alone in each downstream and upstream TLS context; a peer that does not offer it cannot handshake.

## What to know

- **Before 1.40.0**, or with a classical list already set, add the hybrid to `ecdh_curves` in `common_tls_context.tls_params`:

```yaml
common_tls_context:
  tls_params:
    ecdh_curves:
    - X25519MLKEM768
    - X25519
    - P-256
```

- **Turning it off:** set the runtime flag `envoy.reloadable_features.pqc_default_ecdh_curves` to `false` to revert the [new default](https://github.com/envoyproxy/envoy/blob/1756f7ddc57c66c79884b070ecede100643e78d8/docs/root/intro/arch_overview/security/ssl.rst#L67-L85).
- **Pure ML-KEM-1024:** from 1.39.0, `compliance_policies: [CNSA2_202603]` allows [only pure ML-KEM-1024](https://github.com/envoyproxy/envoy/blob/1756f7ddc57c66c79884b070ecede100643e78d8/changelogs/1.39.0.yaml#L1321-L1332). It "may override the other TLS parameters".
- **Seeing what was used:** from 1.39.0, `%DOWNSTREAM_TLS_GROUP%` and `%UPSTREAM_TLS_GROUP%` in access logs show the negotiated group.
