---
title: OpenVPN
icon: openvpn
description: TLS-based VPN whose control channel takes its key agreement from OpenSSL or Mbed TLS.
vendor: OpenVPN
website: https://openvpn.net/community/
purl: pkg:generic/openvpn
---

[OpenVPN](https://openvpn.net/community/) is a TLS-based VPN. Its control channel takes key agreement from OpenSSL or Mbed TLS, and its data channel is symmetric ([AES-GCM or ChaCha20-Poly1305](https://community.openvpn.net/PQCryptoOpenVPN)).

The [TLS 1.3](/tls-1.3/) group comes from the TLS library. With OpenSSL 3.5 or later the project documents hybrid groups such as [X25519MLKEM768](/x25519mlkem768/). OpenVPN Inc's blog says Access Server and its clients "will try to negotiate a post-quantum key exchange mechanism" by default and let older peers use a non-post-quantum one. Which group a community-edition build negotiates by default hasn't been tested.

{: .guidance }
> To require a hybrid group, set `tls-groups X25519MLKEM768`; "a connection that cannot fulfill this requirement will fail".

{: .target }
> CloudConnexa: "Post-quantum key exchange for all customers is planned for January 2027."

## What to know

- **Both peers need OpenSSL 3.5 or later.** Where the library lacks the group, the wiki shows the failure `no suitable key share`.
- **Check the logs first.** From 2.7.0 the log shows `key agreement: <group>` (OpenSSL backend). [OpenVPN Inc advises](https://blog.openvpn.net/ai-threat-to-encryption-post-quantum) enforcing only after logs show all clients support it, accepting that legacy clients "will no longer connect".
- **`--tls-groups` is an expert option.** It replaces the group list, and "using this option improperly will disable [TLS 1.3](https://github.com/OpenVPN/openvpn/blob/v2.7.10/doc/man-sections/tls-options.rst)".
- **`tls-crypt` isn't post-quantum key exchange.** It encrypts the control channel with a pre-shared key, which the man page calls "poor-man's" post-quantum security, with no forward secrecy.
- **Certificates:** the wiki shows an ML-DSA-65 self-signed certificate used with `--peer-fingerprint` and OpenSSL 3.5.0 or later.
