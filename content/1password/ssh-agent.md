---
title: 1Password SSH agent
icon: 1password
description: SSH agent in 1Password that holds Ed25519 and RSA keys; no post-quantum SSH key type is documented.
vendor: 1Password
website: https://developer.1password.com/docs/ssh/
alternate_urls: /op
---

The [1Password SSH Agent](https://www.1password.dev/ssh/agent) lets your Git and SSH clients use the SSH keys you've saved in 1Password. The clients authenticate through it and never get to read your private key.

It only supports [Ed25519](/ed25519/) and [RSA](/rsa/) keys (2048, 3072 or 4096 bits). 1Password doesn't [document](https://www.1password.dev/ssh/manage-keys/) any post-quantum or hybrid key type, and hasn't published an SSH agent roadmap for post-quantum keys. Its [post-quantum posts](https://1password.com/blog/post-quantum-cryptography) cover hybrid `X25519MLKEM768` for the web application and [ML-DSA](/ml-dsa/) [passkeys](/webauthn/) from [version 8.12.44](https://1password.com/blog/post-quantum-passkeys). They don't mention SSH.

## Mitigation

You can consider upgrading to 3072/4096-bit RSA keys or use a different SSH agent.
