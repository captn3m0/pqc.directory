---
title: Traefik
icon: traefikproxy
description: Reverse proxy and ingress controller written in Go that takes its TLS from the Go standard library.
vendor: Traefik Labs
website: https://traefik.io/
purl: pkg:golang/github.com/traefik/traefik/v3
---

[Traefik](https://traefik.io/) is a reverse proxy and ingress controller written in Go. It takes its TLS from the Go standard library.

With no `curvePreferences` set, Traefik uses the [Go defaults](https://github.com/traefik/traefik/blob/43b27758c5ffc5fd92f50652fa1bcb7a4d97cf2b/docs/content/security/tls-algorithms.md). For [TLS 1.3](/tls-1.3/) clients that offer them, those include the hybrid groups [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/). Connections to TLS 1.3 backends offer the hybrid groups too, and "the key exchange offered to the backends is not configurable".

{: .guidance }
> To refuse clients without a hybrid group, set `curvePreferences` to the hybrid names on the `default` TLS option (from 3.8.1).

## What to know

- **A classical-only `curvePreferences` drops post-quantum.** [Setting it](https://github.com/traefik/traefik/blob/43b27758c5ffc5fd92f50652fa1bcb7a4d97cf2b/docs/content/reference/routing-configuration/http/tls/tls-options.md#curve-preferences) replaces the defaults. Post-quantum names are accepted there from 3.8.1, 3.7.21 and 2.11.65, and from 3.8.1 Traefik logs a warning when the list has [no post-quantum group](https://github.com/traefik/traefik/blob/43b27758c5ffc5fd92f50652fa1bcb7a4d97cf2b/CHANGELOG.md#L1-L16). Hybrid only:

```yaml
tls:
  options:
    default:
      curvePreferences:
        - X25519MLKEM768
        - SecP256r1MLKEM768
        - SecP384r1MLKEM1024
```

- **Pure `MLKEM1024`** is available only when listed in `curvePreferences`.
- **ML-DSA certificates:** Traefik can serve them with the private key in PKCS #8 seed format, but clients without ML-DSA support can't connect to those, and public CAs do not issue them yet.
- **The Go toolchain decides.** Groups come from the Go version used to build the binary, not the Alpine base of the [Docker image](https://github.com/traefik/traefik/blob/43b27758c5ffc5fd92f50652fa1bcb7a4d97cf2b/Dockerfile). See [Go](/go/).
