---
title: GitHub
icon: github
description: Code hosting service and its self-hosted Enterprise Server.
vendor: GitHub
website: https://github.com/
---

[GitHub](https://github.com/) hosts Git repositories and the tools around them. Customers can also run it themselves as Enterprise Server.

GitHub's one post-quantum feature is hybrid key exchange for [SSH](/github/ssh/), used by default when the client prefers it: [sntrup761x25519-sha512](/sntrup761x25519-sha512/) since 2025-09-17 and [mlkem768x25519-sha256](/mlkem768x25519-sha256/) since 2026-10-14. Neither is offered in the [United States region of GHE.com](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/). Everything else is classical, and you can't turn off classical algorithms on github.com.

{: .progress }
> mlkem768x25519-sha256 for Enterprise Server SSH is planned for version 3.24; see [Enterprise Server](/github/enterprise-server/).

## Pages

| Page | Covers | State |
|---|---|---|
| [SSH](/github/ssh/) | Key exchange, host keys, user keys, certificate authorities | Hybrid key exchange is default; authentication is classical |
| [HTTPS](/github/https/) | Web, API, Git over HTTPS, registries | Nothing published |
| [Enterprise Server](/github/enterprise-server/) | Versions and administrator configuration | {orange}mlkem768x25519-sha256 planned for 3.24 |
| [Actions](/github/actions/) | OIDC tokens, secrets, attestations, runners | Classical |
| [Authentication](/github/authentication/) | GitHub Apps, [passkeys](/webauthn/), SAML | Classical |
| [Commit signing](/github/commit-signing/) | GPG, SSH and S/MIME verification | Classical |
| [Webhooks](/github/webhooks/) | Delivery and payload signatures | {green}Delivery client offers hybrid key agreement (observed); payload signature is symmetric |
| [GitHub CLI](/github/cli/) | The `gh` client | Inherits from Go |
