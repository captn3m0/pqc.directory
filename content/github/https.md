---
title: GitHub HTTPS
description: TLS for the GitHub website, API, Git over HTTPS and registries; no post-quantum option is published.
vendor: GitHub
website: https://docs.github.com/
---

[GitHub](https://docs.github.com/) serves its website, API and Git over HTTPS from TLS endpoints.

GitHub hasn't said anything about key agreement, [X25519MLKEM768](/x25519mlkem768/) or certificate algorithms on any of them, and has made no commitment for HTTPS. The proofs below show what the endpoints actually negotiate. Its 2025 post-quantum announcement was for SSH only: ["This only affects SSH access and doesn't impact HTTPS access at all."](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/)

Since 2026-10-07, GHE.com refuses TLS clients that offer only [X25519](/x25519/), and ["the affected endpoints will continue to support" P-256 and P-384](https://github.blog/changelog/2026-09-30-x25519-only-tls-ends-for-ghe-com-on-september-15).

## Mitigation

There is nothing to configure on the user's side for HTTPS. Git over SSH to this service offers hybrid key exchange by default and is covered by [GitHub SSH](/github/ssh/).

## Proofs

```proof
github-https
github-api-https
ghcr-https
npm-registry-https
```
