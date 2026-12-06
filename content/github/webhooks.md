---
title: GitHub webhooks
description: HTTPS deliveries from GitHub to a customer endpoint, with a signed payload.
vendor: GitHub
website: https://docs.github.com/en/webhooks
---

[GitHub webhooks](https://docs.github.com/en/webhooks) send an HTTP request to a server of the user's choosing when something happens in a repository or organization.

The payload is signed with HMAC-SHA256 and a shared secret. That's symmetric, so the [move to post-quantum public-key algorithms](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) doesn't affect it.

On the connection itself, a delivery captured on 2026-12-05 offered hybrid [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/), sent an X25519MLKEM768 key share, and listed [ML-DSA](/ml-dsa/) signature schemes among those it accepts. Classical groups are still offered, so your receiving server's own TLS configuration decides what gets negotiated. GitHub hasn't documented any of this.

## Proofs

```proof
github-webhooks
```
